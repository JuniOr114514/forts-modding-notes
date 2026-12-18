# Forts 模组开发经验总集

> 来自一个做了大约一个季度的大型模组：60 把武器、21 个装置、11 种材料、十几个指挥官补丁。
> 下面写的是这一路真正用得上、踩过、验证过的东西，不是官方文档的翻译。
>
> 路径和名字用占位符：`MYMOD` 是模组根目录，`MyWeapon` 是武器，`MY_PROJ` 是弹体，`<指挥官>` 指 `commander-xxx`。
> 结论都来自实机；少数没验证的会标出来。
>
> 欢迎纠错和补充；也欢迎转载、改写（注明出处即可），但请勿用于商业用途。

---

## 0. 先读这一节

Forts 的模组是**数据驱动**的：引擎在启动时读一堆 Lua 表（`Weapons`、`Devices`、`Materials`、`Projectiles`、`Sprites`……），
运行时再跑模组根目录的 `script.lua` 处理事件。这两个环境是分开的，很多"为什么改不动"都出在这里：

1. **数据加载环境**（`weapons/weapon_list.lua`、`devices/device_list.lua`、`weapons/projectile_list.lua`、指挥官补丁……）
   有 `Weapons`/`Devices`/`FindWeapon`/`insertWeapons`，但**没有事件、没有定时器、没有 `data`**（实测 `RegisterEventHandler=nil`、`ScheduleCall=nil`）。
2. **运行时环境**（模组根 `script.lua`）有事件和 `data`，但**没有 `Weapons`/`Devices` 表**（实测 `FindWeapon=nil`）。运行时只能调引擎 API（`EnableWeapon`、`EnableDevice`、`GetLocalTeamId` 之类）。
3. 两个环境之间用 `CallScript` 通信，详见 6.4。

先想清楚你要做的东西属于哪一类，能省很多时间。下面这张表是我实测下来"能做 / 做不了"的大致边界：

| 你想做的事 | 能不能 | 说明 |
|---|---|---|
| 加武器、弹体、装置、材料、科技 | 能 | 这套是模组核心，见 3~5 节 |
| 改原版武器/装置数值 | 能 | 同路径追加执行，但别改原版目录本身（见 1 节） |
| 加指挥官、指挥官补丁 | 能 | 看第 6 节；注意多 pass 和目录名 |
| 自定义胜利条件 / 新玩法模式 | **不能** | 引擎不开放，只能借地图/事件凑 |
| 会行走、会寻路的单位 | **不能** | 没有单位 AI；移动装置只有 `MoveDevice` 且 `MovePeriod` 只能是静态数值 |
| 自定义 UI 界面 / 菜单 | 基本不能 | 做不了新界面；只能用 HUD 控件、外部 UI 框架模组、地图自带的 UI |
| 自由改音乐/播放 | 部分 | `scripts/music.lua` 可以覆盖，但有限制（见 8 节） |
| 运行时改武器/装置表 | 基本不能 | 数据加载完表就定了；运行时只有 `Enable*` 开关 |
| 依赖随机/逐帧逻辑的玩法 | 能，但要自己保同步 | 联机为两边同跑，见 7.3 |

## 1. 项目结构与加载

```
MYMOD\
├─ mod.lua                 元数据
├─ publishedfileid.lua     已发布模组的工坊 id
├─ itemversion.lua         版本号（数字）
├─ displayname.lua         显示名（UTF-16LE）
├─ script.lua              运行时脚本入口
├─ weapons\                武器脚本 + weapon_list.lua / projectile_list.lua
├─ devices\                装置脚本 + device_list.lua
├─ materials\              building_materials.lua
├─ effects\                特效脚本 + media\ 贴图
├─ audio\                  FMOD bank
├─ ui\textures\            HUD 图、详情卡
├─ mods\commander-*\       指挥官补丁（追加到 data\mods\commander-*）
└─ mods\language-*\        语言文件
```

**同路径追加执行**：如果模组里有一个文件，路径和原版/别的模组里的文件完全一样（例如 `devices/device_list.lua`、
`materials/building_materials.lua`、`weapons/beamlaser.lua`、`mods/commander-xxx/weapons/weapon_list.lua`），
引擎会先读原文件、再执行你的文件——于是你的文件可以访问原文件留下的全局变量，往表里追加条目。
路径不一样的新文件（你自己的武器脚本等）则是单独读取。

这带来三个必须记住的推论：

- **`path` 永远指向模组根目录**。把别人的特效、武器脚本拷进来时要按自己的目录重排 `path .. "/..."`。
- **补丁必须放在 `mods\<目标模组运行时目录名>\` 下**。对基础模组指挥官是 `mods\commander-xxx\...`；对 DLC 指挥官也是 `mods\<指挥官名>\...`（它在包里的虚拟路径），不是 `mods\dlc2\...`。
- **本地开发目录名 ≠ 工坊 id**。本地测试时模组的运行时目录名就是文件夹名（如 `MYMOD`），订阅/上传后变成工坊 id。给别的模组打补丁的嵌套路径写的是对方的运行时目录名（工坊 id 或它自己的本地文件夹名），要本地能测就复制一份用本地目录名。两份同时被加载时乘法补丁会叠乘，所以补丁尽量写成**幂等**（`math.max(x, 6)` 而不是 `+1`）。

### 1.1 mod.lua

```
Selectable = true
Category = "Combat"          -- 或 Weapons 等
Priority = 10                -- 加载顺序，数字小的先
RequiresMoonshot = true      -- 或 RequiresHighSeas
SupportsMoonshot = false
SupportsFirebird = false
Include = { "weapon_pack", "dlc2", "3806137280" }   -- 依赖的模组，用运行时目录名
```

`Include` 里的 id 是运行时的模组目录名（比如工坊 id 字符串）。如果用了外部 UI 模组的 API，要把它写进去。

### 1.2 版本与发布

- 版本号常见写三处：`itemversion.lua` 的 `ItemVersion`、`displayname.lua` 里的版本串、（如果模组有）`stringsUTF16.lua` 之类的版本字段。漏一处界面上可能还显示旧号。
- `publishedfileid.lua` 里是既有工坊物品 id 时，**只有该物品所有者账号能更新**；别人（哪怕被列为贡献者）上传会报 not the owner。
- 上传前清掉临时文件、开发文档、备份、`luac.out`、`.git` 等（看上传器行为，有些会打包全部）。
- 上传后目录名变成工坊 id——**给自家模组打补丁的嵌套路径必须用那个 id**，本地开发时用本地目录名复制一份。

## 2. 武器

### 2.1 一个武器文件里有什么

```
Projectile = "MY_PROJ"
ReloadTime = 30                -- 秒
RoundsEachBurst = 1            -- 每次开火连发数
RoundPeriod = 0.02             -- 连发间隔（秒）
MinFireSpeed / MaxFireSpeed    -- 初速区间；区间宽 = 玩家按住可调力度
MinFireRadius / MaxFireRadius  -- 射程控制
MinFireAngle / MaxFireAngle    -- 射角范围
FireEffect = path .. "/effects/xxx_fire.lua"   -- 或 nil
Sprites = { ... }              -- 本体贴图
Root = { Sprite = ..., ChildrenBehind = { { Name = "Head", Pivot = ... } ... } }
BarrelLength = 100             -- 开火点沿瞄准方向的推出距离
SelectionWidth / SelectionHeight / SelectionOffset
RecessionBox = { ... }         -- 净空/让位
Scale = 1
WeaponMass / HitPoints
```

几个实测过、容易搞错的点：

- **开火点**：`BarrelLength` 决定水平推出距离；`Head` 节点（Root 层级里）的 `Pivot.y` 决定垂直高度。把 `Head.Pivot.y` 取原值的一半，开火点会落在光环的垂直中心（例：0.15→0.075、-0.05→-0.025）。`Hardpoint0` 只是**膛口特效/闪光**的挂点，不影响弹体出生位置。
- **`SelectionWidth`/`SelectionHeight`/`SelectionOffset` 只管点选碰撞箱**，跟开火位置、净空无关。净空/让位只看 `RecessionBox`。改 `Selection*` 不会缩放贴图；缩放看 `Scale`/`Root.Scale`。
- 引擎有数值夹断：`BuildTimeComplete`、`ScrapPeriod`、`ReloadTime` 最小 **0.04**；`MinFireSpeed`/`MaxFireSpeed` 最小 **1.0**；`ProjectileSplashDamage` 上限 **±1,000,000**。超了会被夹到边界并在日志刷 `out of bounds`。
- `ReloadTime` 别往大了瞎写（我见过写 200 的，肉眼像"只打一发"）。常规武器 0~30 秒量级。

### 2.2 注册到面板（weapon_list.lua）

`weapons/weapon_list.lua` 里是 `Weapons` 表的条目。常用的字段：

```
SaveName / FileName / Icon / Detail / Prerequisite
BuildTimeComplete / ScrapPeriod
MetalCost / EnergyCost / MetalRepairCost / EnergyRepairCost
MetalReclaimMin / MetalReclaimMax / EnergyReclaimMin / EnergyReclaimMax
PopulationCap / MaxUpAngle / BuildOnGroundOnly / AlignToCursorNormal
RequiresSpotterToFire / SpotterFactor / MaxSpotterAssistance
Enabled / SelectEffect / Tech
GroupButton / CompatibleGroupTypes / MaxWeaponGroupSize
Upgrades = { [ "saveName" ] = { Enabled = true, SaveName = ..., MetalCost = ..., EnergyCost = ... } }
```

- 回收类字段是**比例**（0~1，相对造价），维修类字段是**绝对资源量**。把"回收 100 矿"写成 `100` 会变成 100 倍造价。
- 插入位置：`table.insert(Weapons, IndexOfWeapon("20mmcannon") + 1, {...})` 一类写法。**`IndexOfWeapon` 找不到名字时返回的是表长（不是 nil）**，名字打错会静默插到末尾附近。想控制"排在谁前面"要小心：多次插到同一锚点后面会倒序；要 A 排在 B 前面，可以在 B 之后注册并写 `before = "B"` 这类辅助逻辑，或自己算好顺序。
- 图标是 `ButtonSprite("hud-xxx-icon", "HUD/HUD-xxx", nil, ButtonSpriteBottom, nil, nil, path)`；漏注册会报 `loading texture hud-xxx-icon.jpg`。

### 2.3 连发/散射的四个坑

- **`OnWeaponFired` 是按"发"触发的，不是按"开火"**。`RoundsEachBurst > 1` 时一扣扳机触发 N 次；想每次开火只算一次（扣 COST、放语音、刷提示）要按 `weaponId` + 帧窗口去重，窗口 > `RoundsEachBurst × RoundPeriod`。
- **要连发，`FireEffect` 基本必须有**（实测：能正常连发的原版/模组武器 `FireEffect` 都是非 nil 的，`nil` 的全是单发）。加 `RetriggerFireEffect = true` 让每轮都重播。
- **载体弹（隐形母弹）不能带正常初速**：武器 `MinFireSpeed`/`MaxFireSpeed` 写 1 左右，弹体 `CollidesWithStructure=false`（通常连同 `CollidesWithProjectiles/Beams`），否则一出生就撞掉，`Age` 全不执行。
- **文本索引与语音事件必须对齐**：随机第 n 句文本对应 `_EXn` 之类的事件；改一边不改另一边会"有字没声/声不对文"。

两种连发范式，按需求选：**A 直发可调力度**（武器本身抛射，弹体用 `Age` 一次分裂/喷射多发）；**B 母弹部署**（武器低速发射隐形母弹，母弹按 `Age` 分波次放出 salvo）。B 更适合固定弹幕，A 适合让玩家按住调力度。

### 2.4 新增一把武器的清单

1. `weapons/<Name>.lua`：外观（`Sprites`/`Root`）、数值、`Projectile`。
2. `weapons/projectile_list.lua`：弹体定义（`SaveName` 与 `Projectile` 对上）。
3. `weapons/weapon_list.lua`：注册 + 图标（`ButtonSprite`）。
4. 如有全局系统：`script.lua` 里的角色/COST/解锁表加一行。
5. 语言：武器名 + `Tip2`/`Tip3`（中英各一套，UTF-16LE+BOM）。
6. 可选：FireEffect 特效、详情卡、FMOD 音效。
7. `LuaPlusC.exe -p` 过一遍语法；进游戏看日志。

## 3. 射弹与命中

### 3.1 字段速查（projectile_list.lua）

| 字段 | 作用 | 备注 |
|---|---|---|
| `SaveName` | 唯一名 | 武器 `Projectile`、`Age` 里的 `Type` 都引用它 |
| `ProjectileType` | `bullet` / `mortar` / `missile` / `beam` | 直射/抛物/追踪/光束 |
| `ProjectileSprite` | 贴图 | 隐形弹写 `nil` |
| `ProjectileMass` / `ProjectileDrag` | 质量/阻力 | 负阻力会持续加速，慎用 |
| `ProjectileDamage` | 直伤 | 真正碰撞才结算 |
| `PenetrationDamage` | 穿甲预算（不是层数） | 见 3.2 |
| `ProjectileSplashDamage` / `MaxRadius` / `MaxForce` | 溅射伤/半径/冲击 | 上限 ±1e6 |
| `AntiAirHitpoints` / `AntiAirDamage` | 防空血量/击落伤害 | 1e9 ≈ 不可拦截；负伤害弹要显式 `AntiAirDamage = 0`，否则会通过防空通道"给盾回血"（实测） |
| `Gravity` / `MaxAge` | 重力 / 存活秒数 | 载体一般 Gravity=0 |
| `CollidesWithProjectiles` / `Beams` / `Structure` | 碰撞开关 | 载体三样都要 false |
| `CollidesWithBackgroundMaterials` / `PassesThroughMaterials` | 背景板 / 穿板 | 不是地形 |
| `TrailEffect` | 拖尾 |
| `Effects.Impact` / `.Age` / `.Penetrate` / `.Deflect` | 命中/时间/穿透/弹开特效 |
| `DamageMultiplier` | 对特定装置/材质的倍率 | `{ SaveName = "device", Direct = .., Splash = .. }` |
| `FieldRadius` / `FieldType` / `FieldStrengthMax` 等 | 射弹自带的球形力场 | 见 3.3 |

`Effects.Impact` 按**材质名**或 `"default"` 索引，值是特效路径或 `{ Effect=..., Projectile={...}, Terminate=true }`。
**没有 `CollidesWithTerrain` 这种开关**。地形命中走 `["foundations"]` / `["rocks01"]`（地形块）和 `["ground"]`（表面）三个键，都没有就回落到 `["default"]`。
所以 `default` 里如果挂了会生成 `Projectile` 的分裂项，打山体也会生成子射弹，而且可能穿山。要"打地形不分裂"，就给那三个地形键显式写一个不带 `Projectile` 的爆炸/特效。

### 3.2 穿甲：两道闸

实际穿透层数 = min(动量层数, 穿透伤害层数)。

- **动量闸**（最多能过几层）：第 n 层要求 `质量 × 速度 × PenetrationSpeedMultiplier^(n-1) × 材料 SpeedLossFactor^(n-1) ≥ 材料 PenetrationMomentumThreshold`。
- **穿透伤害闸**（这几层里真穿几层）：`⌊PenetrationDamage ÷ 材料当前 HP⌋`，逐层累计、不衰减。
- 每穿过一层先扣掉那层材料的当前 HP，再按 `PenetrationSpeedMultiplier` 衰减动量，下一层重新过两道闸。
- 每层实际结算的伤害是 `ProjectileDamage`，不是 `PenetrationDamage`。
- `PenetrationDamage = 0` → 一层都穿不了（哪怕是高初速弹）。
- 调参顺序：先 `PenetrationDamage` → 再 `PenetrationSpeedMultiplier` → 最后才碰 `ProjectileMass`（它会连带动击退和护盾判定，改前先在单发上试）。

### 3.3 力场（Field*）

射弹可以带一个球形力场，`FieldType` 是位掩码（可组合）：`FIELD_BLOCK_BEAMS`、`FIELD_BLOCK_ENEMY_PROJECTILES`、`FIELD_DISRUPT_BUILDING`、`FIELD_BLOCK_FIRING`、`FIELD_MAGNETIC`、`FIELD_BLINDING`、`FIELD_BLOCK_SPLASH_DAMAGE` 等；配套字段有 `FieldRadius`、`FieldStrengthMax`、`FieldIntersectionNearest`、`FieldCreatesImpactProjectile`。

实测注意：

- **力场不分敌我**：`FIELD_BLOCK_ENEMY_PROJECTILES` 也会挡友军射弹（`dlc2_CreateProjectileEx` 带 teamId 生成、`CollidesWithFriendlyProjectiles=false` 都没用）。想要"纯盾"只给不会边打边守的弹用。
- **想"真能被打掉"**，让 `FieldRadius` 略小于护盾的拦截半径（约 0.9 倍）：来弹先进判定球扣 `AntiAirHitpoints`，再被力场拦停；相等或更大就变成"寿命内无敌"。

### 3.4 弹体与护盾的交互开关

`DeflectedByShields`、`DestroyShields`、`DisableShields` 三类：弹开（不给盾伤害）/ 一换一（不看血量）/ 破盾（按 `WarmUpTimeDisabled` 重新充能）；三项都不写就按伤害正常结算。做弹幕/盾时这三项要逐弹确认。

### 3.5 Age 时间表

```lua
Effects = {
  Age = {
    t1000 = { Projectile = { Count = 3, Type = "MY_SHOT", Speed = 8000, StdDev = 0.1 } },
    t3600 = { Effect = "effects/xxx.lua" },
    t5001 = { Terminate = true },
  }
}
```

- 键是**毫秒**（`t3600` = 3.6 秒），不是帧。物理帧率固定 25（`FrameRate = 25`），秒↔帧换算：`frame = seconds * 25`。
- `Terminate = true` 后后续 Age 不再执行，收尾时间点要晚于所有生成点。
- 条目里引用的 salvo 表是**全局表**；写在文件末尾的补丁能拿到前面定义的全局。
- 只写 `Effect` 不写 `Projectile` 也能播特效。
- 搬移定义块时小心 `local` 顺序：块里 `local X = FindProjectile(...)` 被后面的块引用，搬走会"声明前使用"报 nil。

```lua
-- 载体弹示例（隐形母弹）
table.insert(Projectiles, {
  SaveName = "MY_CARRIER", ProjectileType = "mortar",
  ProjectileSprite = nil, ProjectileMass = 6, ProjectileDrag = -2,
  ExplodeOnTouch = true, ProjectileThickness = 4.0,
  ProjectileShootDownRadius = 10.0, AntiAirHitpoints = 1000000000,
  CollidesWithProjectiles = false, CollidesWithBeams = false, CollidesWithStructure = false,
  Gravity = 0, TrailEffect = nil,
  Effects = { Impact = {}, Age = { ... }, Deflect = {} },
})
```

## 4. 装置、科技与材料

### 4.1 装置面板（device_list.lua）

装置字段与武器类似：`SaveName`、`FileName`、`Icon`、`Detail`、`Prerequisite`、`BuildTimeComplete`、`ScrapPeriod`、资源成本、`PopulationCap`、`MaxUpAngle`、`BuildOnGroundOnly`、`IgnitePlatformOnDestruct`、`SelectEffect`、`Tech`、`Upgrades`……

- **科技就是 `Tech = true` 的装置**：`Prerequisite = "科技名"` 即可把它当解锁条件；科技面板/建造面板的显示由字段和 `Enabled` 控制。
- **前置条件可以是组合**：`Prerequisite = { { "a", "b" }, { "c" } }`。按引擎读法和原版 `PrerequisiteAlt`/`AddPrerequisite` 的用法，**外层是若干可选方案（任一满足即可），内层是一组必须全部满足的名字**；原版注释举的例子 `{ {"workshop","upgrade"}, {"factory"} }` 就是 (workshop 且 upgrade) 或 (factory)。写之前最好进游戏验证一遍自己的组合。
- 原版 `data/devices/device_util.lua` 提供了 `IndexOfDevice` / `InsertDeviceBefore|Behind` / `FindDevice` / `FindUpgrade` / `RemoveUpgrade` / `AddPrerequisite`。
- `AddPrerequisite(device, prerequisite)` 会把字符串写法规范成嵌套表（还会合并旧的 `PrerequisiteAlt`）。**坑一**：`device.Prerequisite == nil` 会直接崩（`table.insert(nil)`）。**坑二**：传一个表等于"一整组 AND"，想要 OR 要分两次传字符串。**坑三**：`Prerequisite = ""` 的装置别喂给它（会被包成一个空名组）。
- `IndexOfDevice("x")` 找不到时返回 `#Devices` 而不是 nil——锚点名写错不会报错，只会静默插到错误位置。
- `Upgrades` 子表可以是 `["SaveName"] = {...}` 的 map，也可以是数组追加（两种引擎都认），`FindUpgrade` 逐个比 `SaveName`。
- 想给原版装置补前置/改数值：用 `FindDevice("名字")` 拿引用，在数据加载期改；**别改 `data\` 下的原版文件**。另外实测：在 `RegisterApplyMod` 回调里拿到的 `Devices` 条目**没有产量/容量字段**（`EnergyProductionRate` 等是 nil），产量只能通过同路径的装置脚本补丁改全局变量。

### 4.2 材料（materials/building_materials.lua）

- 文件结构：`Sprites`、`Cladding`、`UnderConstruction`、`InheritMaterial`、`StandardNode`、`CableNode`、基类 `Bracing`/`Armor`、`Materials = { ... }`。新材质一般 `InheritMaterial(基类, 覆盖字段)` 生成。
- 常用字段：`SaveName`、`HitPoints`、穿透相关 `PenetrationMomentumThreshold` / `SpeedLossFactor`（以及 `ReflectionMomentumThreshold` 这类）、节点/贴图/图标、`Detail`。
- 贴图/图标要同时准备，缺图会在日志报 `loading texture ...`。
- 属性克制/伤害倍率可以自己用 `DamageMultiplier` 和一组按材质名索引的倍率表实现（本质是一个 5×N 的倍率矩阵）。

## 5. UI、详情卡与提示

### 5.1 HUD 按钮

- `ButtonSprite(name, filename, right, bottom, noDisable, noRollover, path, left, top)`，原版全局 `ButtonSpriteBottom = 0.664`、`StandardMaxUpAngle = 20`。
- 贴图是 **128×256** 宽的四态（`-A` 激活、`-D` 灰、`-R` 悬停、`-S` 选中），p 图放 `ui/textures/HUD/`（路径写 `HUD/HUD-xxx`）。
- 无损做法：用 128 字节标准头 + 未压缩 BGRA 原始像素（128×256 = 131,200 字节）引擎就能读；原版多为 DX10/BC7。素材/家具类可用 texconv 转 `BC7_UNORM`。
- `DetailSprite()` 写死 `.dds` 后缀；用 PNG 就得手写 sprite 表。
- HUD 文字控件（`AddTextControl` 等）只能用在**已知坐标**的固定位置；右上角动态提示走下面的 DynamicUI。

### 5.2 详情卡（Detail）

- 画布 **512×256**；引擎取左上角约 383×236，卡片内可视高度约 172。原版版式：左上两块米色属性板 127×55，位于 `(20,27)` 与 `(20,87)`；插画在 x 150~381、y 10~155。**武器 = 2 块板（建造+维修），装置/材料 = 1 块板**。数字由引擎往板里写，别画。
- 内容底线 y≈153，低于这条被下边框裁掉。
- 可写脚本生成（Pillow）：把原版某张 detail 的板子裁下来当底，人物按盒缩放到固定高度，属性色块圆角贴片，`Cost: %g` 用 `%g`（0.5 别用 `%d`）。
- 接入：武器/装置条目写 `Detail = "hud-detail-xxx"`；或像上面那样在注册函数里自动 `DetailSprite` + `Detail = ...`。

### 5.3 编组按钮（GroupButton）

- `GroupButton`（`hud-group-*` sprite）、`CompatibleGroupTypes`（可混编的其它武器 SaveName，**两边都要登记**）、`MaxWeaponGroupSize`（组上限）。
- 做自己的组图标：64×64 四态 PNG 放 `ui\textures\groups\`；`ButtonSprite` 会把后缀写死 `.dds`，用 PNG 就手写 sprite 表。原版 `GroupButtonSpriteBottom = 0.80973` 可直接用。

### 5.4 右上角提示（DynamicUI）

依赖外部 UI 模组（`Include` 里要有它的运行时 id），通过 `CallScript("mods/xxx/script.lua", ...)` 调：

- `DynamicUI_Show(parent, name, text, duration, colour)` 返回 id（负数为错误码）；**同名项会先移除再重建**。
- `DynamicUI_Update(id, newText)`、`DynamicUI_Kill(id)`、`DynamicUI_SetConfig(...)`；`ShowW`/`UpdateW` 是宽字符版（其实中文用普通版也行）。
- 目标脚本不存在时静默失败（返回负数），不崩游戏。
- 每次调用都是一次跨脚本调用：**只在文本变化时发**，倒计时只显示整秒（`math.ceil`），不要每帧刷。缓存表别用可能为 nil 的 uiId 当键（`t[nil]=nil` 会报错并每帧刷屏）。

## 6. 指挥官

### 6.1 一个指挥官的目录

```
MYMOD\mods\commander-<名字>\
├─ commander.lua
├─ weapons\weapon_list.lua / projectile_list.lua   （可选）
├─ effects\<icon>.lua
└─ mods\<目标模组运行时目录>\weapons\<武器>.lua      （每武器覆盖桩）
```

目录名必须与 `data\mods\commander-<名字>` 对应才会被当作追加补丁。文件夹里的文件执行时机在数据加载期。

### 6.2 commander.lua 基本字段

```lua
dofile("scripts/forts.lua")
Faction = "..."             -- 阵营标识
StringGroup = "..."         -- 语言组名
DescPassive = { "键1", ... }
DescActive  = { "键1", ... }
GaugeDamageHitpoints = ...  -- 被击充能
GaugeAttackHitpoints = ...  -- 攻击充能
CommanderActivationDuration = ...  -- 主动持续（秒）
```

### 6.3 图标（CPIcons）

- 一个指挥官只有**一张**技能图标，名单里所有武器共用它。
- `WeaponsToMark = { "武器SaveName", ... }`，在 `CommanderApplyModBase` 里
  `AddDeviceNodeEffect(teamId, v, "Root", path .. "/effects/<icon>.lua", false)`，再 `RegisterApplyMod(CommanderApplyModBase)`；
  `OnActivation` 里用 `ConfigureDeviceNodeEffect(..., active, false)` 显隐。
- 图标特效文件四件套：`dofile("effects/commander_highlight_util.lua")`、`HighlightIntro()`、`HighlightIcon(path.."/effects/media/CPIcons-XXX.dds")`、`HighlightSparkle()`。贴图 128×128 放 `effects/media/`。
- 实测：**只有 `.tga` 缺 `.dds` 时整张指挥官图标会消失**（该指挥官全部武器）。补法：同规格未压缩 DDS 的 128 字节头 + TGA 像素区（自下而上要翻转）。
- 图标不显示先查三条：`.dds` 在不在 → `RegisterApplyMod` 有没有注册 → 路径对不对。

### 6.4 数值补丁的三个层级

1. **武器文件桩**——`mods\<指挥官>\mods\<目标运行时目录>\weapons\<武器名>.lua`，往里追加执行（`active` 可用）：改装填、射程、激光等。
2. **弹体表**——`mods\<指挥官>\weapons\projectile_list.lua`：改某弹体的 `Age`、倍率表、溅射列表等。
3. **面板数值**——`weapons\weapon_list.lua` / `devices\device_list.lua`：建造时间、造价之类。

重要机制（实测）：

- **ApplyMod 多 pass**：引擎按"队伍 × 主动状态"预构建多套定义，`active` 在 `ApplyMod` 回调里可用；回调会被多次执行——每次都要重新应用，别用"只执行一次"的标记（标记只在单 pass 内有效）。
- **原版指挥官 + 你的补丁会各自注册一次 `CommanderApplyModBase`，倍率是乘算叠加**。例如原版主动 ×0.25 你再 ×0.5 = ×0.125。想让某武器免疫，用排除表单独乘反向系数。
- 你的模组里不要直接改原版指挥官目录的文件；补丁放自己 `mods\...` 下。
- 指挥官脚本环境与模组 `script.lua` **不共享全局函数、不共享 `data`**：跨环境用 `CallScript("mods/<小写模组目录名>/script.lua", TEAM_ANY, "函数名", { ... }, -1)`；路径要用小写目录名。
- `teamId` 在指挥官脚本里是 side id（1/2），在 `OnWeaponFired`/COST 链路里是实际 team id（101/102）。跨环境存键用 `teamId % (MAX_SIDES or 100)` 统一。

### 6.5 已遇到的引擎级坑

- **`OnDeviceMoved` 参数顺序**：引擎实际给的是 `(teamId, temporaryDeviceId, deviceId, saveName)`——第一个 id 是移动事务建的临时装置，完成后被删；第二个才是移动后保留的持久 id。写反了会让状态迁移全丢。
- `MovePeriod` 只能静态数值（写函数会被忽略，退回默认值）；没有移动前取消钩子；`SetWeaponReloadTime` 不能可靠锁开火。
- `ScheduleCall` 的回调**必须是全局函数**（`local function` 会在调度阶段抛错、且不执行）。

## 7. 运行时脚本与全局系统

### 7.1 事件

`script.lua` 里用 `RegisterEventHandler(...)` 注册，常用事件：`Load`、`Restart`（或对应重开）、`Update`、`OnWeaponFired`、`OnDeviceCreated`、`OnDeviceMoved` 等。实测里有用的点：

- `OnWeaponFired` 按"发"触发（见 2.3）。
- `Update` 每物理帧一次（`FrameRate = 25`）；`data.GameTimeFrames` 可读已进行的帧数。
- 重开战斗要把你的 `data` 状态清干净（`Load`/`Restart` 里初始化）。
- 写完记得检查 `RegisterEventHandler("Load", ...)` 那行还在——被注释/删掉不会报错，只是整段逻辑静默失效。

### 7.2 定时解锁 / 定时启用

- 数据加载期把内容注册成 `Enabled = false`，运行时到点调 `EnableWeapon("SaveName", true, 1/2)`（两侧都放）/`EnableDevice`/`EnableMaterial`。
- 实测：**"菜单里可见但锁定、到点自动解锁"做不到**——数据加载环境没有事件/定时器，运行时环境又拿不到 `Weapons` 表；`EnableWeapon` 也绕不过前置。所以只能"开局纯隐藏 + 到点放出"。放出后仍受 `Prerequisite` 科技约束。
- 倒计时用 DynamicUI，逻辑上每秒刷新一次（显示整秒，文本不变就不更新）。
- 留一个测试开关把时间压短，别让它进发布包。

### 7.3 联机与同步

两边各自跑同一套脚本，结果必须一致：

- 只用事件给的数据算，别依赖本地时间/输入。
- 随机数要有同步来源；能用确定性种子就用。
- 单帧内遍历/搜索要有上限和早退；配置表一次性预拼，别在循环里拼字符串。
- 大范围溅射力、力场这类会进同步，能减半就减半。
- 状态只放 `data`，重开清干净；别把状态藏在全局对象或 local upvalue 里。

## 8. 声音（FMOD）

- Studio 版本必须与游戏 `fmodstudio.dll` 匹配（我用的是 **2.02.09**），别升级。
- `.fspro` 只是外壳；内容在 `Metadata\`（XML 对象 + GUID 引用）、`Assets\`（源音频）、`Build\`（产物 bank / GUIDs.txt）。
- 构建：`fmodstudiocl.exe -build <工程>.fspro`，看到 `Build completed successfully`；`-export-guids` 导出事件清单。
- 部署：把 `Build\data\*.bank` 和 `*.strings.bank` **两个都**覆盖到模组 `audio\`，`Get-FileHash` 对一下；重启游戏（不支持 live update）。
- 坑（按踩坑频率排）：
  1. 事件必须挂 `banks` 关系（右键 Assign to Bank 或补 XML），否则 GUIDs 有、bank 里没有。
  2. 加新事件用**克隆一个能出声的事件当模板**；只换"本地定义对象"的 GUID，**Master bus、bank、ParameterProxy 的 destination（ParameterPreset）不能换**——全换会构建不报错但音频不进 bank。
  3. `isStreaming=true` 要同时写 EncodingSetting（encodingFormat、quality、sampleRate），否则按 PCM 打包，bank 体积爆炸。
  4. 3D 环绕：效果链里要有 Spatialiser 预设，否则全地图 2D。
  5. 同名不同后缀并存时以 `Metadata\AudioFile\*.xml` 的 `assetPath` 为准（`Assets\` 里放什么不算数）。
  6. 不要把 FMOD 工程放进 `data\mods\`（工坊包会变大）。
- Lua 侧：特效文件首行 `SoundEvent = "mods/<模组命名空间>/effects/<路径>"`。事件存在但名字写错 = 静音不报错。

## 9. 编码、日志与调试

### 9.1 编码

| 文件 | 编码/换行 |
|---|---|
| 绝大多数 `.lua` | UTF-8 无 BOM，CRLF |
| `projectile_list.lua`（可能被人为改成） | UTF-8 无 BOM，LF |
| `mods\language-*\...\strings.lua` | UTF-16LE + BOM |
| `displayname.lua` | UTF-16LE + BOM |
| `log.txt`（游戏日志） | UTF-16LE + BOM |
| `.md` | UTF-8 LF |

改完别让编辑器偷偷加 BOM/改换行；`LuaPlusC.exe -p <文件>` 检查语法（exit 0），UTF-16 文件别直接喂给它。

### 9.2 日志与探针

- `Log()` 只写 ASCII，**中文必须 `LogW()`**；探针日志建议统一英文。
- 日志在 `Forts\users\<SteamID>\log.txt`，UTF-16LE。PowerShell 读取：
  `$b=[IO.File]::ReadAllBytes($p); [Text.Encoding]::Unicode.GetString($b,2,$b.Length-2)`
- 不确定某条路径会不会被加载时，别推理——在几个候选位置各放一个带唯一 tag 的探针日志，跑一局看日志命中哪个，跑完立刻删。
- 常见日志关键字：`loading texture`（贴图/sprites 没注册）、`attempt to call global '<fn>' (a nil value)`（跨环境调了不存在的函数）、`attempt to index ... nil`（表/局部声明顺序）、`out of bounds`（数值被夹断）、`table index is nil`（缓存表用 nil 做键）。

### 9.3 一些 API 小坑

- `clamp(value, minimum, maximum)` 参数顺序是 (值, 最小, 最大)——写反了会恒等于上界。
- `SetScriptValue` 第三参必须是字符串。
- 逻辑里做 `table.insert(Devices, IndexOfDevice(anchor), ...)` 时记住找不到会回退到 `#Devices`；想"插到某装置后"就是 `+1`，并且多次插同一锚点后面会倒序。
- 数值下限/上限见 2.1；引擎的 `PlayerId`/`TeamId` 语义直接看日志打印的值，别想当然。

## 10. 发布前检查

- [ ] `LuaPlusC.exe -p` 全部通过
- [ ] 每个引用的贴图/特效/音效路径存在（可以脚本 `Test-Path` 扫）
- [ ] 新 SaveName 至少出现在：武器/装置表、图标列表、语言表、脚本里的配置表
- [ ] 进游戏看日志：`loading texture`、`attempt to call`、`nil`、`out of bounds` 清零
- [ ] 调试开关全关（自己加的所有 DEBUG/TEST 常量）
- [ ] 版本号三处一致，扫一遍旧版本号残留
- [ ] 临时探针、备份、开发文档、`.git`、`luac.out` 不进发布包
- [ ] 联机测一局（同步、重开、状态清零）
- [ ] 更新日志写玩家能看懂的话；工程细节留在开发文档

## 11. 关于素材和版权

模组用别人的 IP 做内容，风险要自己心里有数。以我踩过的坑：

- **音乐/语音是最危险的两类**：音乐有内容识别和版权方例行巡查；语音还牵涉声优本人的人格/公开权，很多官方指南**直接禁止"使用音声的二创"和"把语音喂给生成式 AI 加工"**。别碰官方音源、别做 AI 声线。
- 立绘/图标/名字这些，多数同人生态容忍度高，但同样是灰色；官方指南里常明确禁止"不加创作性地复制、描摹、截取素材"，也常见整类禁止"具有游戏性质的二创"。动手前看一眼该 IP 的官方二次创作指南。
- 不收费、不接广告、不冒用官方名义（"官方授权/合作"更别提），写清非官方同人；被权利方点名就配合下架。
- 真正安全的只有原创：概念（玩法、题材、系统）不受版权保护，角色、名字、Logo、曲、画、声音受。只借"点子"，自己重画、自己写、自己录。

---

### 附：常量与速查

- `FrameRate = 25`（物理帧/秒）；Age 键是毫秒；`data.GameTimeFrames`。
- `ButtonSpriteBottom = 0.664`；`StandardMaxUpAngle = 20`；`GroupButtonSpriteBottom = 0.80973`。
- 引擎夹断：`BuildTimeComplete`/`ScrapPeriod`/`ReloadTime` ≥ 0.04；`MinFireSpeed`/`MaxFireSpeed` ≥ 1.0；`ProjectileSplashDamage` 在 ±1,000,000 内。
- 回收字段 0~1 比例，维修字段绝对值。
- 数据环境有表没事件；运行时环境有事件没表；`CallScript` 用小写模组目录名。
- 补丁路径 = 目标的运行时目录名；本地目录名 vs 工坊 id 要各有一套。
- 应用补丁要幂等（会多 pass / 多份叠加）。

---

*如果这份笔记帮到你，欢迎转发或改写（请勿商用）；发现错误或有补充，直接开 issue / PR。*

*本仓库以 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 发布，完整条文见 [LICENSE](LICENSE)。*

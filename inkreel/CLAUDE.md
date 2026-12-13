# InkReel（暂定名）— 项目总纲

2.5D 第一人称射击游戏。引擎 **Godot 4.x（GDScript）**，Forward+ 渲染器。

## 美术风格（最高优先级）
- 1930 年代橡皮管（rubber hose）卡通 + 黑白老胶片。
- **场景是 3D**：低模、手绘贴图、所有物体带黑色墨线描边（深度+法线边缘检测的全屏后处理 `shaders/ink_edges.gdshader`，线条 12fps 抖动）。
- 场景材质用 toon 着色：2~3 阶硬边明暗，不要平滑渐变（`shaders/toon.gdshader`）。
- **角色和敌人是 3D 模型**（不要纸片 billboard）：低模、toon 着色、同样被全屏墨线描边；动作按 **12fps** 取整（一拍二），保留老卡通的顿挫感。
- 第一人称武器（手 + 枪）是序列帧，12fps 播放；现在的帧由 Blender 3D 模型渲染（见「Blender 资产」）。
- 全屏后处理（`shaders/film.gdshader`）：去色、轻微棕褐色调、胶片颗粒、竖向划痕、灰尘点、暗角、亮度闪烁、轻微画面抖动。参数都暴露为 uniform 可调。
- 角色、名字、剧情全部**原创**，不使用、不模仿任何现有卡通角色（特别是迪士尼角色）。

## 美术素材交付规范（给美术）
- 第一人称武器：PNG，透明底，**640×480** 每帧，画面锚点在底部中心。
- 命名：`<武器>_<动作>_<帧号两位>.png`，如 `revolver_fire_03.png`。
- 动作组：`idle`（待机循环）、`fire`（开火）、`reload`（换弹）。换弹时长 = reload 帧数 ÷ 12。
- 放在 `art/weapons/<武器>/`（现有 revolver / smg / shotgun）。以 12fps 播放（冲锋枪 fire 为 24fps），换图无需改代码。
- **交付时请告知 idle 第 1 帧里枪口的像素坐标**，填进 `scripts/weapons.gd` 的 `muzzle`，右键瞄准时会把枪口对到准星下方。

### 音效
- `art/sfx/<名字>.wav`，替换同名文件即可。名字清单见 `dev/gen_sfx.py`（如 `revolver_fire`、`hit_head`、`enemy_die`、`ambience_crackle`）；菜单音效 `ui_hover/ui_click/ui_confirm/ui_back/ui_tick/ui_toggle` 见 `dev/gen_ui_sfx.py`。

### 敌人（3D 模型）
- 现在用的是 Blender 部件包（见上面「Blender 资产」）；没有部件包时退回代码搭的基础几何体。
- 原来的豆豆打手是代码搭的占位模型（`scripts/goon_model.gd`：豆子身体、白脸、馅饼眼、礼帽、橡皮管手脚、白手套、大皮鞋），动作是程序化的。
- 正式模型：导出 **glTF 二进制 `art/enemies/goon/goon.glb`**，放进去就会自动替换占位模型，不用改代码。
  - 单位米，身高约 **1.75m**，脚底在原点，面朝 **+Z**（glTF 默认），低模 + 纯色/手绘贴图（游戏里会套 toon 着色和墨线）。
  - 动画名：`idle`（循环）、`walk`（循环）、`attack`（第 2 帧 = 开枪那一帧，即 1/12 秒处）、`hurt`、`die`。关键帧建议按 12fps 一拍二摆。
  - 可选的变体动画（没有就退回到下划线前的基础名）：`surprise`、`search`、`attack2`、`hurt_head/hurt_left/hurt_right`、`die_spin/die_fly/die_head/die_crumple`。所有倒地动作都要**往身后倒**（敌人死前会先转身面对玩家）。
- 老大"胖老大莫洛"= 同一模型放大 1.55 倍 + 大肚子 + 雪茄（`boss = true`）。
- 旧的 2D 序列帧（`art/enemies/goon/*.png`）已不再使用。

## Blender 资产（Blender 5.3：`C:\Program Files\Blender Foundation\Blender 5.3\blender.exe`）
源文件放 `art/src/`（有 `.gdignore`，游戏不读、不打包），脚本在 `dev/blender/`。
- **打手**：`art/src/goon.blend`。每个部件一个物体（torso、torso_boss、head、cigar、eye_L/R、pupil_L/R、xeye_L/R、hat、shoulder/elbow/hand_L/R、gun、hip/knee/foot_L/R），
  原点 = 关节，父子关系 = 骨架，在 Blender 里转关节就能摆姿势。材质只认名字 ink / paper / grey / gun。
  改完导出：`blender -b art/src/goon.blend --python dev/blender/export_goon.py` → `art/enemies/goon/goon_parts.glb`。
  游戏（`GoonModel._build_kit`）用这些部件替换基础几何体，动作、眨眼、✕ 眼仍由代码驱动。删掉 glb 就退回基础几何体。
  从头重建：`blender -b --factory-startup --python dev/blender/goon.py`（会覆盖 goon.blend）。
- **第一人称枪**：`art/src/guns.blend`，每把枪一个集合 gun_<id>（约定见 `dev/blender/guns.py` 开头）。出帧三步：
  1. `blender -b art/src/guns.blend --python dev/blender/render_guns.py -- [id...] [--quick]`（卡通三阶着色 + Freestyle 墨线，每帧线条抖动）
  2. `python dev/compose_gun_frames.py [id...]`（加手绘火光/烟圈、缩到 640×480、写进 art/weapons/<id>/，打印枪口坐标）
  3. 把打印的枪口坐标填进 `scripts/weapons.gd` 的 muzzle。
  商店里的枪图标：`blender -b art/src/guns.blend --python dev/blender/render_icons.py` → `art/weapons/<id>/<id>_icon.png`（侧面、不带手）。
  动作参数在 `dev/blender/gun_anims.py`（和 2D 版一致）：左轮开火时击锤后扳、弹巢转一格；自动手枪、步枪开火时 3D 弹壳从抛壳窗飞出（所以 weapons.gd 里它们的 casing = "frames"，不再画 2D 弹壳）。
  **瞄准帧**：每把枪还有 `aim`（举枪待机）和 `aimfire`（瞄准开火）两组帧，枪口固定在帧里 (320, 230)，枪从右后方斜着看过去（`render_guns.py` 的 aim_base，角度 AIM_YAW/AIM_PITCH）。
  游戏里右键举枪过半就换成这两组帧（枪先沉下去再抬上来），不再把腰射帧转正放大。只重渲这两组：`render_guns.py -- --anims=aim,aimfire [--skin=...]`。测试：`-- --level=1 --adsshot=<目录>`。
  **造型皮肤**（龙 / 鲨鱼 / 火箭 / 章鱼）：`dev/blender/gun_skins.py` 给每把枪加额外部件（物体名 `<枪>_sk_<皮肤>_*`，平时隐藏），`gun_skin_data.py` 管显示和换材质。
  渲染：`render_guns.py -- --skin=base,dragon,shark,rocket,octopus`（约 15 分钟）→ `compose_gun_frames.py` 写到 `art/weapons/<枪>/skins/<皮肤>/`，打印的枪口坐标填进 `Weapons.SKIN_MUZZLE`；`render_icons.py` 同时出各皮肤的图标。想退回 2D 手绘版：`python dev/gen_placeholder_art.py`、`python dev/gen_longgun_art.py`。

- **道具**：`art/src/props.blend`，物体名 = 道具名（medkit / ammo / coffee / crate / bottle / tnt / loot_<宝物 id>），材质名见 `dev/blender/props.py` 开头。
  改完导出：`blender -b art/src/props.blend --python dev/blender/export_props.py` → `art/props/props_kit.glb`（顺便出预览图 `art/src/props_preview.png`）。
  游戏里 `Props.kit(名字, 父节点)` 取模型，没有就退回代码搭的基础几何体。道具上的字（炸药、弹、999、柜门的弹药、保险箱的保险）也在部件包里，是贴着表面（炸药桶是绕着圆柱）的文字几何体，
  字体 `C:/Windows/Fonts/simhei.ttf`；咖啡热气是代码加的。墙上的招牌（`LevelBuilder.label_sign`）是受光照的漆字，要紧贴墙面摆（离墙 ≤ 1cm）。

## 代码约定
- 目录：`scenes/` 场景，`scripts/` 脚本，`shaders/` 着色器，`art/` 美术素材。
- 动画帧率统一常量 `ANIM_FPS = 12`。
- 按键：`Game.BIND_ACTIONS` / `DEFAULT_BINDS`（`scripts/game.gd`）统一注册，玩家在 设置 → 按键设置 里改，存在 `user://settings.cfg` 的 binds 里（正数 = 键盘物理键码，负数 = 鼠标键）。屏幕上的操作提示用 `Game.hint_text()` 生成，跟着改键变。
- 全局单例 `Game`（`scripts/game.gd`，autoload）：关卡表 `LEVELS`、存档 `user://save.cfg`、设置 `user://settings.cfg`、音乐、字幕卡转场。
- 关卡 = `scripts/levels/level_xxx.gd` 里的 `static func build(b: LevelBuilder) -> Dictionary`，用 `LevelBuilder`（`scripts/level_builder.gd`）的 box/cyl/omni/crate/car… 搭场景，
  返回 player_pos、waves（每波若干敌人：route 巡逻点 / alert 直接冲过来 / boss）、exit_pos、exit_size、door（铰链节点，清场后打开）。加关卡 = 写一个文件 + 在 `Game.LEVELS` 加一行。
- UI 统一用 `UiKit`（`scripts/ui_kit.gd`）的海报风按钮/面板/滑条。
- 每一步都要先能跑、经人工确认画面后，再进入下一步。

### 配乐
- `art/music/menu.wav`、`level.wav`、`boss.wav`，首尾无缝循环，替换同名文件即可（目前是 `dev/gen_music.py` 合成的占位曲）。

## 开发路线
0. 总纲（本文件）
1. 原型：3D 房间 + 第一人称移动 + 2D 手枪（待机/开火/换弹）+ 胶片后处理 + 描边 ✓
2. 2D billboard 敌人（8 方向、状态机）✓
   - 移动：NavigationRegion3D 运行时烘焙导航网格 + NavigationAgent3D（A* + 漏斗 + RVO 避让）。
   - 状态：巡逻 → 警觉(!) → 追击 → 攻击 ⇄ 搜索(?)；受击闪白击退；死亡压扁冒星星。
   - 测试：`-- --dirtest=<目录>` 截 8 方向对照图；`-- --autoshot=<目录>` 跑一遍战斗流程截图。
3. 武器手感 ✓
   - 三把枪（左轮半自动 / 冲锋枪全自动 / 双管霰弹 9 弹丸），1/2/3 或滚轮切换；数据全在 `scripts/weapons.gd`。
   - 右键举枪瞄准（视野拉近、减速、散布变小、灵敏度按视野缩放）；开火输入缓冲 0.15s。
   - 后坐力上跳后自动回落；开火震屏 + 视野冲击；动态准星（散布可视化）；命中 ✕ / 爆头 / 击杀圈；POW!/BONK! 拟声词。
   - 音效管理 `scripts/sfx.gd`（`Sfx.play` / `Sfx.play_at`）；海报风 HUD `scripts/hud.gd`。
   - 打包：`dev/build.ps1` → `../build/InkReel.exe`。
4. 关卡、字幕卡过场、菜单、存档、音乐 ✓ ← 当前
   - 三幕：事务所（2 波）→ 后巷（夜景、2 波）→ 十三号仓库（货架迷宫 + 老大"胖老大莫洛"：1.55 倍大、1000 血、四连发）。
   - 清场后门打开、出现"出口"标记，走进去过关 → 成绩字幕卡（用时/击倒/爆头/中弹）→ 下一幕；第三幕后"剧终"。
   - 主菜单（继续/新游戏/选关/设置/退出），Esc 暂停菜单（继续/设置/重开本幕/回主菜单），死亡按 R 重开本幕。
   - 射击反馈（`scripts/fx.gd`）：卡通速度线弹道（玩家和敌人都有，敌人的更慢更粗，配枪口火光）、枪口光照亮场景、
     打中敌人溅墨水、打中墙面冒灰掉碎屑（偶尔跳弹声）、击杀/爆头顿帧、2D 枪口烟、弹壳（冲锋枪每发抛壳，左轮/霰弹换弹时抛壳）。
   - 敌人倒地清理：躺 1 秒 → 越闪越快 → "噗"一团墨烟 → 戴光环的 3D 小幽灵扇着翅膀飘上天。特效帧 `dev/gen_fx_art.py`，音效 `dev/gen_fx_sfx.py`。
   - 人物全部改为 3D 模型（打手、老大、小幽灵、主菜单打手）。测试：`-- --level=1 --posetest=<目录>` 截 待机/走路/开枪/受击/倒地 五个动作。
   - 场景交互（`scripts/props.gd`，关卡里用 `Props.xxx(b.root, ...)` 摆放）：
     - 拾取物（走过去自动捡）：医疗包 +25 / 大医疗包 +60 / 弹药盒（三把枪各补 2 个弹匣，上限初始备弹 2 倍）/ 热咖啡（8 秒移速 ×1.4、换弹 ×1.6）。血满不捡医疗包。打手倒下 30% 掉弹药、12% 掉医疗包，老大必掉。
     - 能打坏：木箱（可藏道具）、酒瓶、炸药桶（范围伤害 + 炸飞 + 连锁引爆，也会伤到玩家）。敌人的子弹也能打坏它们。
     - 按 F（交互键）：墙上的急救柜 / 弹药柜（只能开一次）、拉杆。准星对着时屏幕上出现提示。
     - 吊货：朝货堆或绳子开一枪（或拉拉杆）就砸下来，压扁下面的人。第三幕有两摞。
   - 近战（默认 V）：左手白手套直拳，55 伤害 + 击退，打不到人就打场景物件（能砸开木箱）。
   - 音效 `dev/gen_prop_sfx.py`。测试：`-- --level=1 --propshot=<目录>`（急救柜/木箱/酒瓶/炸药桶/近战）、`-- --level=3 --cargoshot=<目录>`（吊货）。
   - 可交互物件的标识：每隔两三秒闪一下白色四角星光（`Props.mark`）；准星对准时整个物件泛白光（`shaders/highlight.gdshader`）。用过的（开过的柜子、拉下的拉杆、掉下的吊货）去掉标识。普通布景没有这两样。
5. 搜打撤模式「寻宝夜行」✓（主菜单 → 寻宝夜行）
   - 大本营「老约翰当铺」（`scripts/pawnshop.gd`）：卖保险柜里的宝物换钱；买下一局的装备（防弹背心 +50 血 / 子弹带 备弹翻倍 / 幸运硬币 宝物 +30%）；出发。
   - 关卡随机生成（`scripts/levels/level_raid.gd`）：N×M 房间网格，随机深度优先迷宫 + 额外回路；入口在角落，撤离点在走得最远的房间；
     房间主题（事务所/仓库/酒窖）、宝物、木箱、炸药桶、保险箱（按 E 撬 1.6 秒，会引来打手，蹦出 2~3 件宝物）随机摆放。
   - 无限闯关：层数越深房间越多（3×3 → 4×4）、打手越多越硬、宝物越值钱、稀有宝物越常见；每 3 层一个老大（必掉 3 件高级宝物）。隔一阵子从远处房间来一队增援。
   - 撤离：站进撤离圈 3 秒 → 选「继续深入」（背包里的宝物继续带着冒险）或「带着宝物回当铺」（存进保险柜）。死了 / 放弃：背包和装备全丢。
   - 宝物表、价值、装备价格都在 `scripts/raid.gd`。存档 `user://save.cfg` 的 [raid] 段（钱、保险柜、最深层数、累计收入）。
   - 测试：`-- --raid=N --raidshot=<目录>`（第 N 层：入口、鸟瞰图、捡宝物、撬保险箱、撤离）、`-- --pawnshot=<目录>`（当铺界面）。
   - 小地图（`scripts/minimap.gd`，左上角）：跟着玩家转，墙/掩体、附近的打手（发现你的带白圈）、出口/撤离点（星，出了范围贴边指方向）、宝物（菱形）、医疗包/弹药。
   - 背包（`scripts/backpack.gd`，默认 B）：带着的宝物、三把枪的弹药和皮肤、身上的装备。游戏不暂停。交互默认改成 F。
6. 武器商店（当铺 → 武器商店，三页）✓
   - 枪械：三个栏位（手枪 / 长枪 / 重武器），每栏可买第二把：自动手枪 $450、杠杆步枪 $900、喇叭枪 $1200（`Weapons.DATA` 的 slot/price/desc）。买下后选装哪把，`Weapons.loadout()`。
     新枪的手绘帧：`python dev/gen_placeholder_art.py pistol`、`python dev/gen_longgun_art.py rifle blunderbuss`。
   - 升级：每把枪 伤害/弹匣/换弹/精准，身上 防弹衣/弹药袋/拳套/胶底鞋，各 5 级，永久（`Weapons.stats()` 算最终数值，`Weapons.price()` 定价）。
   - 皮肤：象牙白/乌木黑/斑马纹/赌场格子/鎏金雕花（`shaders/weapon_skin.gdshader`，只改枪身的中间灰度，手套、墨线、火光不变）。买一次所有枪都能用。
   - 存档 [shop] 段：upgrades、weapons、loadout、skins、skin_of。测试参数：`--loadout=pistol,rifle,blunderbuss --skin=gilded`（只改内存）。
   - 测试：`-- --level=N --levelshot=<目录>` 截关卡机位 + 清场后出口；`-- --menushot=<目录>` 截菜单、字幕卡、成绩卡。测试模式不写存档。
7. 敌人 AI（`scripts/enemy.gd`）✓
   - 包抄（状态 FLANK）：交上火的打手 ≥2 个时，最近的正面压制，其余按方位分到玩家左右 70°、左右 130°、正后方，跑到位再打；追丢了也分头从不同方向摸过去。喊"包抄他！"。挤门口卡住会往旁边让一步。测试：`-- --raid=2 --flanktest=<目录>`（打印每人在玩家周围的方位角）。
   - 掩体：开了两三枪 / 挨了枪 / 被玩家举枪瞄着 → 找附近障碍物背对玩家那一侧（胸口高度射线被挡住）跑过去蹲 1~2 秒（`cower`），再冒头打。
   - 士气 morale：挨枪、附近同伴倒下 / 投降都会降。血少或士气低 → 抱头逃跑（`flee`，跑向离玩家更远的地方），跑远了猫一会儿再回来；被追到 3 米内多半投降，少数拼命。
   - 喊话（默认 T）：准星对着的打手按 血量、士气、逃跑中、被逮正着、举枪瞄准、身边同伴数 算投降概率。投降：举手发抖、枪掉地上、算击倒（掉落照常），之后不还手；
     拒绝：骂一句马上开枪，下次更难劝降。没被对着的只会被吵醒。老大只在血少或被震晕时才可能投降。小地图上投降的画成空心圈。
   - 头顶台词用 `say()`。音效 `shout`（警哨）、`enemy_surrender`（长号）：`python dev/gen_ai_sfx.py`。测试：`-- --level=1 --aitest=<目录>`。
8. 手感与地形 ✓
   - 开火：武器帧带弹簧后坐（往后顶、上翻、随机歪向一边，回弹过头一点再归位），瞄准时减半。
   - 受伤（`scripts/hurt_fx.gd`）：指向打你那个人的墨色月牙（跟着转身转）、溅在受伤那一侧的墨团（往下淌、慢慢褪）、镜头往反方向一缩、枪被震歪、声音闷一下（SFX 总线低通）；血量 < 35% 时四周墨边跟着心跳一张一缩，配 `heartbeat` 音效。测试：`-- --level=1 --hurtshot=<目录>`。
   - 搜打撤地形（`level_raid.gd` 的 `_terrain`）：平地 / 高台（坡道 + 栏杆）/ 下沉坑（坡道）/ 水渠（木板桥，打手不下水）/ 露天院子（没屋顶、泥地、篱笆、路灯、月亮）。入口和撤离房间永远是平地。`--raidshot` 会给每种地形截一张 t_<地形>.png。
9. 警察行动（剧情三幕改成警察任务）✓
   - 三幕：大通账房（楼道破门，大厅 + 锁着的里间，有人质）→ 码头后巷（巷子里的打手 + 尽头锁着的货栈，两个人质）→ 十三号仓库（隔墙两扇门，逮捕胖老大莫洛）。关卡 info 里 `"police": true`、`"officers"`、`"civilians"`（kind civ / hostage）。只有一波，不开出口门；全部处理完 → "现场控制！" → 回到起点（警车 / 楼道）报告。
   - 总管 `scripts/police.gd`（Police）：记账、上铐（F 按住 1 秒）、证物（嫌犯投降 / 倒下掉的枪，F 收起）、闪光弹（G，每幕 3 个；1.2 秒后爆，8 米内看得见的人震晕 4 秒，玩家看着会白屏）、小队指令、结算评分 S~F（成绩卡显示明细和违规扣分）。
   - 违规：对投降 / 震晕 / 没发现你的 / 逃跑的嫌犯开枪，打死投降的，打伤 / 打死平民，误伤警员。
   - 门 `scripts/door.gd`（Door.make）：碰撞第 3 层（值 4），导航网格只烘第 1 层所以门是通路；F 开关、Q 开条缝、V 踹开（门后 2.2 米内的人被撞晕）；锁着的门只能踹。AI 走近自动开门（锁门只有打手能开）。
   - 平民 `scripts/civilian.gd`：听到枪声乱跑、蹲下抱头；喊话（T）多半举手；举手的 / 震晕的上铐带走，人质 F 解救。
   - 警员 `scripts/officer.gd`：灰制服、大檐帽、星形警徽（GoonModel.variant = "cop"；平民 "civ"）。C = 对着门：堆门 → 踹门 → 扔闪光弹 → 交叉进屋清房；对着投降的人：去铐上；对着地面：去那里待命。X = 归队跟随。没发现警察 / 被震晕的嫌犯先喊话，在打人的才开枪；射线上有平民 / 自己人不开枪。
   - 打手：会在玩家和警员里挑最近、看得见的打（组 police_units）；`stun()` 震晕；面对警察投降概率 +0.15；老大血 < 35% 或被震晕时也可能投降。新动作 cuffed / tied / panic / order。小地图：警员星形、平民方块。
   - 音效 `python dev/gen_police_sfx.py`。测试：`-- --level=N --policeshot=<目录>`（开局、新造型动作、C 指令破门、喊话、上铐、证物、结算卡）。

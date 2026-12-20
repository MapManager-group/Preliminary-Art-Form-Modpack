# Minecraft 26.3 · 客户端模组清单

## 建筑、选材与输入

| 模组 | 用途 | 前置/关联 | 标签 |
| --- | --- | --- | --- |
| [Lorian’s Arch Orbit](https://github.com/MapManager-group/Lorian-Arch-Orbit) | 使用建筑色轮、调整交互距离、显示不可见方块并切换远景模式 | Architectury API、Fabric API<br>关联 Radial、Bobby、Voxy | 建筑辅助、选材、自托管 |
| [Axiom](https://modrinth.com/mod/axiom) | 使用选区、笔刷和地形工具编辑世界 | Fabric API | 建筑编辑 |
| [WorldEdit](https://modrinth.com/mod/worldedit) | 批量填充、替换、复制和粘贴方块 | — | 建筑编辑 |
| [WorldEdit CUI](https://modrinth.com/mod/worldedit-cui) | 在世界中显示 WorldEdit 选区边界 | 关联 WorldEdit | 建筑编辑、可视化 |
| [MaLiLib](https://modrinth.com/mod/malilib) | 为投影、信息显示和放置工具提供配置与热键支持 | 关联 Litematica、MiniHUD、Tweakeroo | 前置库 |
| [Litematica](https://modrinth.com/mod/litematica) | 加载原理图，对照投影搭建并统计材料 | MaLiLib | 建筑投影 |
| [SchematicPreview](https://modrinth.com/mod/schematicpreview) | 预览原理图，方便挑选建筑文件 | Fabric API、Litematica、MaLiLib | 建筑投影 |
| [MiniHUD](https://modrinth.com/mod/minihud) | 在屏幕上显示坐标等信息，叠加亮度和区块边界 | MaLiLib | 信息显示 |
| [Tweakeroo](https://modrinth.com/mod/tweakeroo) | 调整方块放置方式，自动补充手中物品 | MaLiLib | 建筑辅助 |
| [Roughly Enough Items (REI)](https://modrinth.com/mod/rei) | 浏览物品并查询合成配方和用途 | Architectury API、Cloth Config API、Fabric API | 选材、配方 |
| [Better Search](https://modrinth.com/mod/bettersearch) | 支持用多种语言搜索物品 | Fabric API | 选材、搜索 |
| [Jade](https://modrinth.com/mod/jade) | 显示准星所指方块或实体的信息 | Fabric API | 信息显示 |
| [Command Keys](https://modrinth.com/mod/commandkeys) | 将常用命令绑定到按键 | Mod Menu | 快捷键 |
| [Radial](https://modrinth.com/mod/radial) | 通过轮盘菜单选择常用操作 | Fabric API<br>关联 Lorian’s Arch Orbit | 快捷操作 |
| [Mouse Tweaks](https://modrinth.com/mod/mouse-tweaks) | 用拖动和滚轮快速转移物品 | — | 物品管理 |
| [Zoomify (Zoom)](https://modrinth.com/mod/zoomify) | 放大远处的建筑细节并调节倍率 | Fabric API、Fabric Language Kotlin、YACL | 视角控制 |
| [IME Shift Fix](https://github.com/KamishiroKomugi/IME-Shift-Fix) | 修复 Windows 输入法下右 Shift 失效或误触未绑定操作的问题 | — | 输入修复、自托管 |
| [Too Many Shortcuts](https://modrinth.com/mod/too-many-shortcuts) | 扩展按键绑定方式，支持组合键 | Fabric API、Fabric Language Kotlin | 快捷键 |
| [XPlus KeyHints](https://modrinth.com/mod/xplus-keyhints) | 在游戏内显示按键提示和操作指引 | Fabric API | 快捷键、引导 |

## 渲染、远景与性能

| 模组 | 用途 | 前置/关联 | 标签 |
| --- | --- | --- | --- |
| [Sodium](https://modrinth.com/mod/sodium) | 优化区块渲染，减少绘制开销 | — | 渲染优化 |
| [Iris Shaders](https://modrinth.com/mod/iris) | 加载和切换光影包 | Sodium | 光影 |
| [Sodium Extra](https://modrinth.com/mod/sodium-extra) | 扩展 Sodium 的动画、粒子和画面选项 | Sodium | 视频设置 |
| [Reese's Sodium Options](https://modrinth.com/mod/reeses-sodium-options) | 重新组织 Sodium 视频设置界面 | Sodium | 视频设置 |
| [Voxy](https://modrinth.com/mod/voxy) | 用简化模型显示远处的地形和建筑 | Fabric API、Sodium | 远景渲染 |
| [Bobby](https://modrinth.com/mod/bobby) | 缓存到访过的区块，在服务器视距外继续显示 | — | 远景渲染 |
| [Optimized Block Entities（OBE）](https://modrinth.com/mod/obe) | 优化方块实体渲染，支持调整显示距离 | Fabric API | 渲染优化 |
| [ModernFix-mVUS](https://modrinth.com/mod/modernfix-mvus) | 减少内存占用，优化加载和资源重载 | Fabric API | 加载优化、内存 |
| [ScalableLux](https://modrinth.com/mod/scalablelux) | 加快方块光和天空光的传播计算 | — | 光照优化 |
| [Lithium](https://modrinth.com/mod/lithium) | 优化方块更新、实体和物理计算 | — | 逻辑优化 |
| [Dynamic FPS](https://modrinth.com/mod/dynamic-fps) | 游戏闲置或切到后台时降低资源占用 | Fabric API | 资源管理 |
| [ImmediatelyFast](https://modrinth.com/mod/immediatelyfast) | 加快界面、文字等即时渲染 | — | 渲染优化 |
| [Debugify](https://modrinth.com/mod/debugify) | 修复原版游戏中的已知问题 | — | 错误修复 |
| [C2ME](https://modrinth.com/mod/c2me-fabric) | 并行处理区块生成、加载和读写 | — | 区块优化 |
| [macOS Input Fixes](https://modrinth.com/mod/macos-input-fixes) | 修复 macOS 下 Shift 滚动和 Control 点击的输入问题 | — | 输入修复、macOS |
| [Ixeris](https://modrinth.com/mod/ixeris) | 独立处理输入事件，减轻高回报率鼠标带来的卡顿 | — | 输入优化 |
| [Jasione](https://modrinth.com/mod/jasione) | 减少读取枚举值时产生的临时数组 | — | 内存优化 |
| [Particle Core](https://modrinth.com/mod/particle-core) | 剔除不可见粒子，按类型控制粒子生成量 | Fabric API、Fabric Language Kotlin、Fzzy Config | 粒子优化 |

## 世界、材质与展示

| 模组 | 用途 | 前置/关联 | 标签 |
| --- | --- | --- | --- |
| [Simple Datapacks](https://modrinth.com/mod/simple-datapacks) | 新建世界时可直接选用预置数据包 | 关联 Cloth Config API | 世界创建 |
| [Packed Packs](https://modrinth.com/mod/packed-packs) | 分组管理资源包和数据包，支持多选和拖动排序 | Fabric API | 资源管理 |
| [Continuity](https://modrinth.com/mod/continuity) | 配合资源包让相邻方块的纹理连成一片 | Fabric API | 材质 |
| [BetterGrassify](https://modrinth.com/mod/bettergrassify) | 让草地等方块的顶面纹理延伸到侧面 | Fabric API | 材质 |
| [Sodium Shadowy Path Blocks (SSPB)](https://modrinth.com/mod/sodium-shadowy-path-blocks) | 恢复土径等非完整方块的平滑明暗效果 | Sodium | 光照、材质 |
| [LambDynamicLights - Dynamic Lights](https://modrinth.com/mod/lambdynamiclights) | 让手持或掉落的发光物品照亮周围环境 | Fabric API | 动态光照 |
| [Flashback](https://modrinth.com/mod/flashback) | 录制游戏过程，回放并编辑镜头 | Fabric API | 录像、回放 |
| [Better MC Screenshots](https://modrinth.com/mod/better-mc-screenshots) | 预览截图并在游戏内浏览相册 | Fabric API | 截图 |
| [Renice Shot](https://modrinth.com/mod/renice-shot) | 拍摄高分辨率截图 | Fabric API | 截图 |
| [Picture Mode](https://modrinth.com/mod/picture-mode) | 用等距视角拍摄世界和建筑 | Fabric API | 建筑摄影 |
| [Simple Image Renderer](https://modrinth.com/mod/simple-image-renderer) | 将物品、方块或实体渲染为正交或等距视图 | — | 素材导出 |

## 界面、地图与联机

| 模组 | 用途 | 前置/关联 | 标签 |
| --- | --- | --- | --- |
| [Cubes Without Borders](https://modrinth.com/mod/cubes-without-borders) | 使用无边框全屏窗口，方便切换到其他应用 | 可选关联 Mod Menu、YACL、Cloth Config | 窗口管理 |
| [Progress Peek](https://modrinth.com/mod/progresspeek) | 在任务栏显示游戏加载进度 | — | 界面、加载提示 |
| [Mod Menu](https://modrinth.com/mod/modmenu) | 查看已安装模组并打开配置界面 | Fabric API、Text Placeholder API | 模组管理 |
| [YOSBR](https://modrinth.com/mod/yosbr) | 首次启动时提供默认选项，保留玩家后续修改 | — | 默认设置 |
| [Simple Menu](https://modrinth.com/mod/simple-menu) | 自定义主菜单按钮、样式和窗口标题 | Collective | 界面定制 |
| [ModListMemory](https://modrinth.com/mod/modlistmemory) | 记住模组列表滚动位置或置顶最近查看的模组 | Cloth Config API、Mod Menu | 模组管理 |
| [Mod Loading Screen](https://modrinth.com/mod/mod-loading-screen) | 显示模组加载进度 | — | 加载界面 |
| [Language Reload](https://modrinth.com/mod/language-reload) | 加快语言切换，支持备用语言 | Fabric API | 语言 |
| [EnhancedTooltips](https://modrinth.com/mod/enhancedtooltips) | 扩展物品悬停提示 | Fabric API、YACL | 信息显示 |
| [Xaero's Minimap](https://modrinth.com/mod/xaeros-minimap) | 在屏幕角落显示周围地形并标记路径点 | Fabric API | 地图 |
| [Xaero's World Map](https://modrinth.com/mod/xaeros-world-map) | 在全屏地图上查看已探索区域 | Fabric API | 地图 |
| [XaeroPlus](https://modrinth.com/mod/xaeroplus) | 扩展小地图和世界地图的标记与显示功能 | Fabric API、Xaero’s Minimap、Xaero’s World Map | 地图扩展 |
| [No Chat Reports](https://modrinth.com/mod/no-chat-reports) | 在服务器允许时关闭聊天消息签名 | Fabric API | 聊天、隐私 |
| [No Chat Restrictions](https://modrinth.com/mod/no-chat-restrictions) | 恢复因账号限制而不可用的客户端聊天入口 | Fabric API | 聊天 |
| [Chat Tools](https://modrinth.com/mod/chat-tools) | 提供消息时间戳、提醒、过滤和聊天宏 | Cloth Config API | 聊天 |
| [Chat Heads](https://modrinth.com/mod/chat-heads) | 在聊天消息旁显示发送者头像 | — | 聊天 |
| [Chat Animation](https://modrinth.com/mod/chatanimation) | 为新消息添加平滑入场动画 | — | 聊天 |
| [Locator Heads](https://modrinth.com/mod/locator-heads) | 在定位栏中用头像标识玩家 | Fabric API | 联机、定位 |
| [LAN World Plug-n-Play (mcwifipnp)](https://modrinth.com/mod/mcwifipnp) | 扩展单人世界对局域网开放时的设置 | Fabric API | 局域网联机 |
| [Fast Server Pings](https://modrinth.com/mod/fastserverpings) | 加快多人游戏服务器列表的状态刷新 | — | 联机、性能优化 |
| [ViaFabricPlus](https://modrinth.com/mod/viafabricplus) | 选择协议版本，连接其他游戏版本的服务器 | Fabric API | 联机、跨版本 |
| [Auto Reconnect Reforged](https://modrinth.com/mod/autoreconnectrf) | 断开连接后自动尝试重连服务器 | Mod Menu、YACL | 联机 |
| [3D Skin Layers](https://modrinth.com/mod/3dskinlayers) | 将玩家皮肤的外层显示为立体模型 | Fabric API | 外观 |
| [Capes](https://modrinth.com/mod/capes) | 显示来自多个平台的玩家披风 | Fabric API、Fabric Language Kotlin | 外观 |

## 前置与配置支持

| 模组 | 用途 | 前置/关联 | 标签 |
| --- | --- | --- | --- |
| [Fabric API](https://modrinth.com/mod/fabric-api) | 为 Fabric 模组提供通用接口和事件 | — | 前置库 |
| [Architectury API](https://modrinth.com/mod/architectury-api) | 为跨加载器模组提供统一接口 | Fabric API<br>关联 REI | 前置库 |
| [Fabric Language Kotlin](https://modrinth.com/mod/fabric-language-kotlin) | 为 Kotlin 编写的 Fabric 模组提供运行环境 | — | 运行库 |
| [Cloth Config API](https://modrinth.com/mod/cloth-config) | 为模组提供配置界面组件 | — | 配置库 |
| [YetAnotherConfigLib (YACL)](https://modrinth.com/mod/yacl) | 为模组生成可交互的配置页面 | Fabric API | 配置库 |
| [Collective](https://modrinth.com/mod/collective) | 为 Serilum 系列模组提供通用功能 | 关联 Simple Menu | 前置库 |
| [Text Placeholder API](https://modrinth.com/mod/placeholder-api) | 解析文本占位符并处理动态文本 | 关联 Mod Menu | 前置库 |
| [Fzzy Config](https://modrinth.com/mod/fzzy-config) | 为模组提供配置界面、校验和同步功能 | Fabric API、Fabric Language Kotlin<br>关联 Particle Core | 配置库 |

# Alpha 版本 → Beta 版本 Mod 候选审查报告

## Beta 恢复与补充

两个客户端在 `b1.0` 中均提供以下五个模组。“恢复”表示该模组在对应的 `a1.4` 中已有，重构时曾暂时移除。

| 模组 | 26.2 | 26.3 | 用途 |
| --- | --- | --- | --- |
| Fast Server Pings | 恢复 | 恢复 | 加快服务器列表刷新 |
| ViaFabricPlus | 恢复 | 恢复 | 跨版本连接服务器 |
| macOS Input Fixes | 恢复 | 恢复 | 修复 macOS 滚动和鼠标输入问题 |
| Cubes Without Borders | 恢复 | 新增 | 提供无边框全屏窗口 |
| Progress Peek | 恢复 | 新增 | 在任务栏显示游戏加载进度 |

## 不再随包提供

| 类别 | 模组 | 原因 |
| ---------- | ------------------------------------------------------------------------ | -------------------------------------------------------- |
| 性能与光影 | Async | 服务器Mod，兼容性风险大 |
| 性能与光影 | AsyncParticles | 异步粒子兼容性风险大 |
| 性能与光影 | BadOptimizations | 可能涉及光照贴图、粒子和方块实体渲染缓存，优化收益不明显 |
| 性能与光影 | Fast Noise | 对建筑用客户端优化收益不明显 |
| 性能与光影 | Faster Iris Shadow Mapper（FISM） | Iris更新已包含其功能 |
| 性能与光影 | More Culling | 影响建筑细节渲染 |
| 联机与协议 | Packet Fixer | |
| 前置库 | Forge Config API Port、LibJF、ZConfig | |
| 界面与窗口 | Buildup Menu Button、Visual Keymap | |
| 媒体播放 | Mcedia Core | 依服务器实际需求而定 |
| 媒体播放 | Mcedia China Media Platforms Resolver | 依服务器实际需求而定 |
| 媒体播放 | McediaTV | 依服务器实际需求而定 |

## 其他新增模组

| 模组 | 用途 |
| -------------------------- | -------------------------------------------------------- |
| Better Search | 支持中英文搜索物品，方便选材 |
| SchematicPreview | 预览原理图，方便挑选建筑文件 |
| Particle Core、Fzzy Config | 优化粒子渲染，后者提供配置支持 |
| Jasione | 减少读取枚举值时的临时内存分配 |
| Voxy（26.3 新增） | 提供远景渲染，可与 Bobby 按需切换 |
| XPlus KeyHints（26.3 新增） | 在游戏内提供中英文建筑快捷键提示 |
| IME Shift Fix（仅26.3） | 修复 Windows 输入法下右 Shift 失效和未绑定操作误触的问题 |

**26.3 过渡版本说明**　Voxy 在 `a1.4.1` 已加入。该版临时引入的 IMBlocker 和 Keybind Bug Fixes 在 `b1.0` 中均已移除，相关按键问题由 IME Shift Fix 处理。Bobby 和 Too Many Shortcuts 在 `a1.4` 已有，`a1.4.1` 暂时移除，`b1.0` 恢复使用。

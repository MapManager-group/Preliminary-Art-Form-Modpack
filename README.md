# Preliminary Art Form

本仓库使用 [Packsmith](https://github.com/DavidBlackCN/Packsmith) 维护 Minecraft 26.2、26.3 和 26.4 的 Fabric 客户端整合包。每个版本独立管理依赖和配置，构建后导出 Modrinth 整合包。

## 构建第一个包

安装 Git、Node.js 24、pnpm 10+ 和 Java 21，克隆本仓库后，在仓库根目录运行以下命令。

```sh
pnpm install --frozen-lockfile
pnpm menu
```

在首页按 Tab 选择实例，进入 **检查与构建 → 构建当前实例** 并确认。首次构建时，按提示下载并校验打包工具 Pakku。

构建完成后，按终端提示打开输出目录，将其中的 `.mrpack` 导入启动器。例如，`client-26.2` 的输出目录为 `dist/client-26.2/build-*/`。

## 维护整合包

| 想做什么 | 从哪里开始 |
| --- | --- |
| [新建整合包、导入 MRPACK 或迁移到新版](docs/instances.md) | 管理工程 |
| [添加或更新 Mod、资源包和光影](docs/content.md) | 管理当前实例 |
| [导入已经测试过的 Mod](docs/intake.md) | 从实机采集 → 对照与应用 |
| [找到刚在游戏里改过的配置](docs/intake.md#查找和导入配置) | 管理当前实例 → 配置管理 |
| [让 AI 助手只保留指定配方或设置](docs/intake.md#只保留部分配方或设置) | 对照与应用 → 按功能提案选择 |
| [构建、下载预览包和发布](docs/release.md) | 检查与构建 · GitHub Actions |

常用操作也可以直接用命令完成，运行 `pnpm mp help` 查看用法。

[CLI 源码](https://github.com/DavidBlackCN/Packsmith-CLI) · [模板许可 CC0 1.0](LICENSE)

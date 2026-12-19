# 贡献指南

客户端按 Minecraft 版本独立维护。先从 [workspace.json](workspace.json) 选择 `client-26.2`、`client-26.3` 或 `client-26.4`。包版本来自各实例的 `pakku.json`，游戏版本、Fabric Loader 与托管依赖来自 `pakku-lock.json`。打包工具版本见 [toolchain.json](toolchain.json)。

## 修改与验证

1. 在仓库根目录按 [README](README.md) 准备环境。运行 `pnpm mp deps compare` 对照实例，通过 `pnpm menu` 或 [依赖管理命令](docs/content.md) 生成预览。核对新增项目、前置、精确版本及分发侧别，再对每个目标运行 `pnpm mp deps apply --prepared <编号> --target <实例 ID>`。由 Pakku 生成锁文件。
2. 从启动器迁移内容时按[实机采集指南](docs/intake.md)操作。新增内嵌文件需核对来源、许可与哈希。不得提交账号、凭据、存档、缓存、个人设置或生成产物。
3. 对每个受影响的实例执行 `pnpm check --target <实例 ID>` 和 `pnpm build --target <实例 ID>`。核对导出包中 Mod 的客户端侧别和所有计划分发的文件。
4. 发布前用隔离的客户端导入构建产物，检查选材、投影、选区、撤销和保存重进。涉及联机功能时再检查对应服务器环境。用户可见变更以英文记入[更新日志](docs/CHANGELOG.md)。

## 升级依赖时的注意事项

- 三个实例都在 `pakku.json` 将 C2ME（`VSNURh3q`）和 Simple Datapacks（`Re6xQ62Z`）指定为 `BOTH`，供单人世界使用。仅查看锁内自动识别的侧别会将它们归为服务端。构建后查看 `modrinth.index.json` 的 `env.client`，确认客户端会安装两项。
- 本轮迁移使用原生 Pakku 1.5.0 批量导入精确版本。Packsmith 3.0.0-dev.6 的依赖预览会检查平台标记的必需项。Zoomify 2.17.2 的通用文件同时列出 KotlinLangForge，Fabric 客户端只采用 Fabric Language Kotlin，不装 Forge 适配器。
- 26.2 的 Voxy 0.2.19-beta 在平台指定 Sodium 0.9.1，JAR 的 Fabric 声明同时接受 0.9.2，当前采用 0.9.2。26.3 的 Voxy 0.2.20-beta 也与 Sodium 0.9.2 配套使用。更新任一项时一并检查 Iris、Sodium Extra 和 Reese’s Sodium Options。

## 提交与发布

每次提交只处理一个可以独立回退的改动。先检查 `git status` 和 `git diff`，按路径暂存，再用 `pnpm run commit` 或 Git 提交。沿用 Gitmoji 和 Conventional Commits，标题不超过 72 个字符。

```text
✨ feat(mod): 新增建筑辅助工具
🐛 fix(config): 修正默认键位
📝 docs: 更新构建说明
```

预览产物和发布草稿见[构建与发布](docs/release.md)。工具本身的源码和测试由 [Packsmith CLI](https://github.com/DavidBlackCN/Packsmith-CLI) 维护。

## 历史文档

旧 v2 的[开发指南](docs/v2/DEVELOPMENT.md)、[启动器同步](docs/v2/LAUNCHER_SYNC.md)、[发布流程](docs/v2/RELEASE.md)和[架构说明](docs/v2/WORKFLOW_ARCHITECTURE.md)保留供查阅。当前命令以 `pnpm mp help` 为准。

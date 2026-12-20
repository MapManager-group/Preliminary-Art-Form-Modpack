# 贡献指南

客户端按 Minecraft 版本独立维护。先从 [workspace.json](workspace.json) 选择 `client-26.2`、`client-26.3` 或 `client-26.4`。包版本来自各实例的 `pakku.json`，游戏版本、Fabric Loader 与托管依赖来自 `pakku-lock.json`。打包工具版本见 [toolchain.json](toolchain.json)。

## 修改与验证

1. 在仓库根目录按 [README](README.md) 准备环境。运行 `pnpm mp deps compare` 对照实例，通过 `pnpm menu` 或 [依赖管理命令](docs/packsmith/content.md) 生成预览。核对新增项目、前置、精确版本及分发侧别，再对每个目标运行 `pnpm mp deps apply --prepared <编号> --target <实例 ID>`。由 Pakku 生成锁文件。
2. 从启动器迁移内容时按[实机采集指南](docs/packsmith/intake.md)操作。新增内嵌文件需核对来源、许可与哈希。不得提交账号、凭据、存档、缓存、个人设置或生成产物。
3. 对每个受影响的实例执行 `pnpm check --target <实例 ID>` 和 `pnpm build --target <实例 ID>`。核对导出包中 Mod 的客户端侧别和所有计划分发的文件。
4. 发布前用隔离的客户端导入构建产物，检查选材、投影、选区、撤销和保存重进。涉及联机功能时再检查对应服务器环境。用户可见变更以英文记入[更新日志](docs/CHANGELOG.md)。

## 提交与发布

每次提交只处理一个可以独立回退的改动。先检查 `git status` 和 `git diff`，按路径暂存，再用 `pnpm run commit` 或 Git 提交。沿用 Gitmoji 和 Conventional Commits，标题不超过 72 个字符。

```text
✨ feat(mod): 新增建筑辅助工具
🐛 fix(config): 修正默认键位
📝 docs: 更新构建说明
```

预览产物和发布草稿见[构建与发布](docs/packsmith/release.md)。工具本身的源码和测试由 [Packsmith CLI](https://github.com/DavidBlackCN/Packsmith-CLI) 维护。

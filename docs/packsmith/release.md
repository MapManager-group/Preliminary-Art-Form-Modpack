# 构建和发布整合包

## 在本地构建

运行 `pnpm menu`，进入 **检查与构建**。选 **构建当前实例** 会先检查工程、依赖锁和分发文件，再导出并核对整合包。要同时导出多个版本，选 **构建多个实例**，勾选后按 Enter。

进度页显示当前实例、阶段和已用时间。按 Esc 可取消，批量任务中尚未开始的实例也会停止。已完成的构建会保留。

只做客户端包时，在 `workspace.json` 中将实例的 `artifacts` 设为 `["modrinth"]`。没有服务端专用依赖和覆盖文件时，构建会跳过服务端 ZIP 及其下载。若要保留 MRPACK 中的服务端专用内容，Pakku 1.5.0 会同时生成服务端包。下载失败时请核对提示中的文件并重试，只使用 `dist/` 中通过校验的产物。

也可以在仓库根目录直接运行命令。下面以 Minecraft 26.2 为例，第一条命令会下载并校验 Pakku，之后可直接运行第二条。

```sh
pnpm bootstrap
pnpm build --target client-26.2
```

只有一个实例或已设置默认实例时，可以省略 `--target`。只想检查工程时用 `pnpm check`。如果本机装了多个 Java 版本，可以用环境变量 `PACKSMITH_JAVA` 指定 Java 21 的可执行文件路径。

选 **查看最近构建产物** 可以找到本次输出的文件。每次构建单独保存在 `dist/<实例 ID>/build-*/`，包含所选格式的整合包、构建报告和 `SHA256SUMS` 校验清单。发布前请用启动器导入客户端包，并实际启动需要分发的服务端。

如果从实机应用改动后提示构建失败，先检查已写入的文件。排除错误后直接重新构建即可。

## 从 GitHub 下载预览包

1. 暂存改动后，用 Git、编辑器或工作台的 **提交改动** 完成提交，再推送到开发分支。升级 Packsmith 时，一起提交 `package.json` 和 `pnpm-lock.yaml`，让 CI 与本地安装同一版本。
2. 在 GitHub 的 **Actions → CI** 打开这次运行，从 **Artifacts** 下载 `preview-<实例 ID>`，解压后取出整合包。预览保留 14 天。

分支推送和 PR 通常只构建受影响的实例。只改说明文档时可能没有预览包。要重新构建全部实例，选 **Actions → CI → Run workflow**。

## 创建发布草稿

先更新实例 `pakku.json` 中的 `version`，提交并推送。**包版本取自标签指向的提交，Git 标签可以按你的习惯命名。** 例如，给当前提交打上 `A1.4` 标签。

```sh
git tag A1.4
git push origin refs/tags/A1.4
```

- **标签对应的工程只有一个实例**，推送标签后自动生成草稿。
- **有多个实例**，在 **Actions → Draft Release → Run workflow** 中填写 `tag` 和 `target`。标签保留原有大小写，实例 ID 以该标签下的 `workspace.json` 为准。即使设过默认实例，也需要明确选择。

到 **Releases** 核对附件、填写更新说明，再手动发布。同一个标签已有草稿或正式发布时，工作流会保留原内容。

## 构建需要 CurseForge 密钥时

将 `CURSEFORGE_API_KEY` 配置为仓库的 Actions secret。要让预览使用密钥，请向默认分支或受保护分支推送，或在这些分支上手动运行 CI。PR 无法读取密钥。发布时使用受保护的标签，或从默认分支手动运行 **Draft Release**。

[返回 Packsmith](../README.md)

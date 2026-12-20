# 管理 Mod、资源包、光影和数据包

知道要装哪个项目时，直接在 `pnpm menu` 中选 **管理当前实例**。已经在游戏里试过某个 Mod，想保留那一版，可以[从实机采纳依赖](intake.md#保留实机里的-mod)。

## 添加、更新和移除

| 任务 | 操作 |
| --- | --- |
| 添加项目 | 选 **添加依赖**，输入名称、项目链接或 ID。多个项目用逗号分隔，例如 `Lithium, Faithful 32x`。核对作者和平台，再选择发布版本。 |
| 更新到兼容的稳定版 | 选 **检查更新**，在可更新的项目中勾选。已固定的版本会跳过。 |
| 指定版本或移除 | 进入 **Mod**、**资源包**、**光影** 或 **数据包**，选中项目后选择 **更新指定版本** 或移除。移除前查看还有哪些项目依赖它。 |

查询 CurseForge 需要在启动工作台前设置环境变量 `CURSEFORGE_API_KEY`。

工作台会先在副本里计算改动。确认前看一眼随之增删的前置 Mod，尤其是多个项目共用的依赖。确认后只更新当前实例的 `pakku-lock.json`。需要导出时，选 **检查与构建 → 构建当前实例**。

如果预览列出 **同步侧别**，说明 Pakku 会一并落实 `pakku.json` 中已有的分发设置。例如 `SERVER → BOTH` 表示该项目将同时分发给服务端和客户端。核对项目名、配置键和新侧别后再确认，无需手动改锁。

### 将数据包预置到客户端

在 **添加依赖** 中搜索 [Higher Heights](https://modrinth.com/datapack/higher-heights-datapack) 或输入 `neXxXU3U`，选择 **Higher Heights · 数据包**。同一项目也提供 Mod。数据包按 Minecraft 版本和 `datapack` 标签匹配，Fabric 实例也能选择 ZIP。不同高度对应不同文件，更新和迁移时都要核对文件名。

Higher Heights 默认分发给服务端。如果要让客户端玩家自行选择是否启用，在该实例的 `pakku.json` 中将以下规则合并到已有的 `projects`，保留其他设置。

```json
{
  "projects": {
    "neXxXU3U": { "side": "CLIENT" }
  }
}
```

构建后，`.mrpack` 的下载清单会把 ZIP 放到 `datapacks/`，无需把 ZIP 提交到仓库。这里的“可选”指玩家选择是否在世界里启用。启动器安装整合包时仍会下载文件。请确认实例支持从该目录加载数据包，或将文件放入相应存档的 `datapacks/`。

也可以用命令行预览。以下示例针对名为 `client-26.3` 的 26.3 实例，选择 4064 高度版本。

```sh
pnpm mp deps search neXxXU3U --type datapack --target client-26.3
pnpm mp deps add --project neXxXU3U --type datapack --release b4hOE2mV --target client-26.3
```

核对后用 `pnpm mp deps apply --prepared <预览编号>` 写入。更新时将 `add` 换成 `update` 并指定新发布 ID。移除时用 `remove`，省略 `--release`。项目规则会保留，方便下次添加。

### 平台要求和 JAR 声明不一致时

Fabric 实例遇到 Modrinth 依赖冲突时，Packsmith 会下载相关 JAR，核对哈希并读取 `fabric.mod.json`。

- 通用发行文件列出了仅供 Forge 或 NeoForge 使用的前置时，预览会说明跳过原因。锁中可能仍有这条引用，无需手动删除。
- 平台指定的版本与候选锁不同时，先核对两个版本和 JAR 允许的范围。确认接受后，工作台只为本次预览保留候选版本。命令行使用 `pnpm mp deps apply --prepared <编号> --accept-runtime`。

缺少适用前置、版本不兼容或证据不足时，无法强制写入。更换文件或版本后请重新预览。

## 随包分发自己的文件

把有权分发的文件放进实例目录，按谁需要它来选位置。打包后，覆盖目录下面的路径就是游戏里的路径。

| 分发给谁 | 实例内的文件路径示例 |
| --- | --- |
| 客户端和服务端 | `.pakku/overrides/kubejs/server_scripts/press.js` |
| 仅客户端 | `.pakku/client-overrides/resourcepacks/my-pack.zip` |
| 仅客户端的自制数据包 | `.pakku/client-overrides/datapacks/my-world.zip` |
| 仅服务端 | `.pakku/server-overrides/config/rules.toml` |

例如，自制的客户端 Mod 可以放在 `.pakku/client-overrides/mods/my-mod.jar`。把文件随仓库提交，升级游戏版本时自行核对兼容性。平台更新不会替换这些本地文件。

## 一起维护多个实例

工程有多个实例时，进入 **管理工程 → 多实例依赖**，勾选要比较的实例。

- 用 **对照依赖** 查看同一项目在各实例中的版本。若某个实例缺少该项目，选 **从其他实例添加**，为它匹配兼容版本。
- 批量添加、更新或移除时，先看每个实例的预览，再勾选要写入的实例。某个版本暂时没有适配文件，可以跳过它。

列表中可以输入关键词筛选，按空格勾选，`a` 全选当前结果，`i` 反选。按 Esc 先清除筛选，再返回上一级。

在命令行运行 `pnpm mp deps compare` 可以对照所有实例的依赖。其他操作见 `pnpm mp deps --help`。

[返回 Packsmith](../README.md)

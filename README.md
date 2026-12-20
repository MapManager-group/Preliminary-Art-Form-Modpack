# Preliminary Art Form

[English](README_en.md)

> "preliminary art form" is about the trance you have when working on a thing for so long that it becomes second nature.
>
> -- C418, One.

一个简单且全面的建筑专用整合包，包含了所有你需要的建筑创作工具和辅助功能。

**Preliminary Art Form** 起初是为 **LorianStudio** 的建筑社区服务器设计的定制客户端，因此有内部开发别名 **LorianDesign**，后续计划发展为支持多版本的原版 Minecraft 全能建筑设计整合包。

## 客户端工程

本仓库使用 [Packsmith](https://github.com/DavidBlackCN/Packsmith) 和 [Pakku](https://github.com/juraj-hrivnak/Pakku) 维护 Fabric 客户端，按 Minecraft 版本分别导出 Modrinth `.mrpack`。

| Minecraft | 工程目录                              | 实例 ID         |
| --------- | ------------------------------------- | --------------- |
| 26.2      | [packs/client-26.2](packs/client-26.2) | `client-26.2` |
| 26.3      | [packs/client-26.3](packs/client-26.3) | `client-26.3` |
| 26.4      | [packs/client-26.4](packs/client-26.4) | `client-26.4` |

## 本地检查与构建

准备 Git、Node.js 24、pnpm 10.28.2 和 Java 21。Java 21 用于运行 Pakku，游戏使用启动器为相应版本选择的运行环境。克隆仓库后在根目录运行以下命令。

```sh
pnpm install --frozen-lockfile
pnpm bootstrap
pnpm check --target client-26.3
pnpm build --target client-26.3
```

也可以运行 `pnpm menu`，按 Tab 切换实例。构建产物位于 `dist/<实例 ID>/build-*/`，包含客户端包、构建报告和 SHA-256 校验清单。

## 项目文档

- [客户端 Mod 清单](docs/modlist) · [默认按键绑定](docs/keybindings.md)
- [更新日志](docs/CHANGELOG.md) · [贡献指南与提交规范](CONTRIBUTING.md)
- [工程与实例](docs/packsmith/instances.md) · [托管依赖与自有文件](docs/packsmith/content.md)
- [从实机采集和迁移](docs/packsmith/intake.md) · [构建与发布](docs/packsmith/release.md)

## 许可证与来源

项目沿用 [MIT 许可证](LICENSE)。当前工作流基于 [Packsmith](https://github.com/DavidBlackCN/Packsmith)。第三方 Mod、工具和素材遵循各自许可证。

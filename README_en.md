# Preliminary Art Form

[简体中文](README.md)

> "preliminary art form" is about the trance you have when working on a thing for so long that it becomes second nature.
>
> -- C418, One.

A simple yet comprehensive modpack dedicated to building, with the creative tools and utilities needed for architectural work.

**Preliminary Art Form** began as a custom client for the **LorianStudio** building community server, hence its internal development alias **LorianDesign**. It is planned to evolve into a multi-version, all-purpose building and design modpack for vanilla Minecraft.

## Fabric clients

We use [Packsmith](https://github.com/DavidBlackCN/Packsmith) and [Pakku](https://github.com/juraj-hrivnak/Pakku) to export a separate Modrinth `.mrpack` for each Minecraft version.

| Minecraft | Project                               | Target ID       |
| --------- | ------------------------------------- | --------------- |
| 26.2      | [packs/client-26.2](packs/client-26.2) | `client-26.2` |
| 26.3      | [packs/client-26.3](packs/client-26.3) | `client-26.3` |
| 26.4      | [packs/client-26.4](packs/client-26.4) | `client-26.4` |

## Check and build

Install Git, Node.js 24, pnpm 10.28.2 and Java 21 for Pakku. Let the launcher choose the game runtime. From the repository root, run the following commands.

```sh
pnpm install --frozen-lockfile
pnpm bootstrap
pnpm check --target client-26.3
pnpm build --target client-26.3
```

Alternatively, run `pnpm menu` and use Tab to switch targets. Find the pack, build report and SHA-256 checksums under `dist/<target>/build-*/`.

## Documentation

- [Client mod list](docs/modlist) · [Default key bindings](docs/keybindings.md)
- [Changelog](docs/CHANGELOG.md) · [Contributing](CONTRIBUTING.md)
- [Projects](docs/packsmith/instances.md) · [Dependencies](docs/packsmith/content.md)
- [Import from a test instance](docs/packsmith/intake.md) · [Build and release](docs/packsmith/release.md)

## License and credits

The project retains its [MIT license](LICENSE). The current workflow is based on [Packsmith](https://github.com/DavidBlackCN/Packsmith). Third-party mods, tools and assets retain their own licenses.

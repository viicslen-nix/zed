<div align="center">

# Zed

**The Zed editor, its extensions, and a Home Manager module, packaged as one flake.**

[![Zed](https://img.shields.io/badge/editor-Zed-084CCF?style=flat-square)](https://zed.dev)
[![flake-parts](https://img.shields.io/badge/built_with-flake--parts-7EBAE4?style=flat-square&logo=nixos&logoColor=white)](https://flake.parts)
[![Home Manager](https://img.shields.io/badge/Home_Manager-module-41439A?style=flat-square)](https://github.com/nix-community/home-manager)

</div>

Zed built from upstream `main`, a Zed extension for
[phpantom_lsp](https://github.com/AJenbo/phpantom_lsp), and a Home Manager
module with my settings. A subflake of
[viicslen-nix/nixos](https://github.com/viicslen-nix/nixos), but the module
needs only home-manager.

## Use it

```nix
{
  inputs.zed.url = "github:viicslen-nix/zed";
  # home-manager:
  imports = [inputs.zed.homeManagerModules.default];
  modules.programs.zed = {
    enable = true;
    phpantom.enable = true; # optional
  };
}
```

| Option | Effect |
| --- | --- |
| `enable` | Zed with [`config/settings.json`](config/settings.json) (vim mode, JetBrains keymap, no telemetry); in-editor edits survive |
| `phpantom.enable` | phpantom LSP and its extension, first PHP server |

`enable` also:

- turns on MCP integration and adds a Rust toolchain for dev extensions;
- adds a `zed` command that runs `zeditor` through home-manager's wrapper;
- persists `~/.config/Zed` when `modules.functionality.impermanence` auto-persists.

The editor stays home-manager's `pkgs.zed-editor`, not this flake's build.

<details>
<summary><b>All outputs</b></summary>

| Output | What |
| --- | --- |
| `packages.<system>.default` / `.zed-editor` | Zed from upstream `main` |
| `packages.<system>.phpantom-zed-extension` | The phpantom extension |
| `overlays.default` | Both packages, plus [`nix-zed-extensions`](https://github.com/DuskSystems/nix-zed-extensions) |
| `homeManagerModules.default` / `.zed` | The module, plus `nix-zed-extensions`' |
| `overlays.zed-extensions` / `homeManagerModules.zed-extensions` | `nix-zed-extensions` alone |
| `formatter`, `checks` | treefmt, statix |

Systems: `x86_64-linux`, `aarch64-linux`, `x86_64-darwin`, `aarch64-darwin`.

</details>

<details>
<summary><b>Bumping phpantom</b></summary>

`version` is a literal in `flake.nix`, and `extensions/phpantom/Cargo.lock`
is both the build's lockfile and the one installed into the source. After
`nix flake update phpantom-lsp-src`, regenerate that lockfile from the new
revision's `zed-extension/` and bump `version`.

</details>

## Working on it

```bash
nix fmt           # deadnix, statix, alejandra
nix flake check
nix build .#phpantom-zed-extension
```

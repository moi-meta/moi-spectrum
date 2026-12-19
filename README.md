# moi-spectrum

Convert HSV to packed RGB with a small native plugin for moi. It uses ABI 1. There are no additional binaries or permissions.

**[2.1.1](https://github.com/moi-meta/moi-spectrum/releases/tag/v2.1.1)** · [moi SDK](https://github.com/moi-meta/moi#installation) 0.71.0 or later in the 0.x series

**Targets** Windows x64, Linux x64, macOS ARM64 and x64, Android ARM64 and x86-64

The [editor metadata](moi-editor.json) ships with this version. Run `moi deps .` in your project to load it in VS Code and Zed. For an older SDK, keep the [previous release](https://github.com/moi-meta/moi-spectrum/releases/tag/v2.1.0).

## Use in a project

Run from the directory containing `moi.json`.

```sh
moi add moi-spectrum@2.1.1
```

```scheme
(import moi-spectrum:spectrum)
(spectrum/hsv->rgb 180 100 100)  ; #x00ffff
(spectrum/hsv->rgb -60 100 100)  ; #xff00ff
```

Call `spectrum/hsv->rgb` in a running app after the plugin is registered. For a ready-made palette with keyboard navigation, use [moi-swatches](https://github.com/moi-meta/moi-swatches). Hue wraps at 360 degrees. Saturation and value are integer percentages from 0 to 100. The result is a packed `#xRRGGBB` integer.

See [Palette](https://github.com/moi-meta/moi/tree/main/examples/palette) for a working example.

## Compatibility

Version 2 renames the package and library from `spectrum` to `moi-spectrum`. The conversion API and ABI 1 implementation still support moi 0.24.0 through 0.x. Remove a direct old pin after migrating its callers. [moi-swatches](https://github.com/moi-meta/moi-swatches) 3.1.0 depends on this version. Old archives remain available with earlier SDKs. See [package migration](https://github.com/moi-meta/moi/blob/main/docs/libraries.md) for moi 0.61.0.

Run `moi publish . --output out` to validate and package the source locally. See [LICENSE](LICENSE) for terms.

## Release probe

From a [moi 0.61.0 or later](https://github.com/moi-meta/moi/blob/main/docs/testing.md#testing-an-app) checkout, run `moi test --suite package-probe --source ../moi-spectrum`. This builds a temporary release from the local package and runs [the probe](tests/probe/main.moi) with the SDK’s expectations.

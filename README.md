# moi-spectrum

Use [moi-spectrum 3.0.0](https://github.com/moi-meta/moi-spectrum/tree/v3.0.0) with [moi 0.85](https://github.com/moi-meta/moi/blob/v0.85.0/docs/sdk-upgrades.md). The catalog also admits 1.0.0-rc.1, 1.0.0-rc.2 and stable 1.0.x. For an older SDK, keep [2.2.0](https://github.com/moi-meta/moi-spectrum/tree/v2.2.0) and its original pins.

Convert HSV to packed RGB with a small native plugin for moi. It registers the conversion function with the ABI 2 plugin host. There are no additional binaries or permissions.

**Targets** Windows x64, Linux x64, macOS ARM64 and x64, Android ARM64 and x86-64

The [editor metadata](moi-editor.json) ships with this version. Run `moi deps .` in your project to load it in VS Code and Zed.

## Use in a project

Run from the directory containing `moi.json`.

```sh
moi add moi-spectrum@3.0.0
```

```scheme
(import moi-spectrum:spectrum)
(spectrum/hsv->rgb 180 100 100)  ; #x00ffff
(spectrum/hsv->rgb -60 100 100)  ; #xff00ff
```

Call `spectrum/hsv->rgb` in a running app after the plugin is registered. For a ready-made palette with keyboard navigation, use [moi-swatches](https://github.com/moi-meta/moi-swatches). Hue wraps at 360 degrees. Saturation and value are integer percentages from 0 to 100. The result is a packed `#xRRGGBB` integer.

See [Palette](https://github.com/moi-meta/moi/tree/main/examples/palette) for a working example.

## Upgrading

Run `moi update moi-spectrum` for a direct dependency. If [Swatches](https://github.com/moi-meta/moi-swatches) owns the dependency, update Swatches to 4.1.0 instead. The `hsv->rgb` signature and packed RGB result are unchanged.

Run `moi publish . --output out` to validate and package the source locally. See [LICENSE](LICENSE) for terms.

## Release probe

From a [moi 0.85.0 or later](https://github.com/moi-meta/moi/blob/main/docs/testing.md#testing-an-app) checkout, run `moi test --suite package-probe --source ../moi-spectrum`. This builds a temporary release from the local package and runs [the probe](tests/probe/main.moi) with the SDK’s expectations.

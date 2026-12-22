# moi-spectrum

Native HSV to RGB color conversion without external libraries.

**5.0.0** for moi 2.0.0-beta.1 · [API reference](https://moi-meta.github.io/moi/v2.0.0-beta.1/#moi-spectrum@5.0.0) · [Registry](https://moi-meta.github.io/moi-registry/?package=moi-spectrum@5.0.0) · [For moi 1.1](https://github.com/moi-meta/moi-spectrum/tree/v4.0.0)

Convert HSV to packed RGB with a small native plugin for moi. It registers the conversion function with the ABI 2 plugin host. There are no additional binaries or permissions.

**Targets** Windows x64, Linux x64, macOS ARM64 and x64, Android ARM64 and x86-64

The [editor metadata](moi-editor.json) ships with this version. Run `moi deps .` in your project to load it in VS Code and Zed.

## Use in a project

Run from the directory containing `moi.json`.

```sh
moi add moi-spectrum@5.0.0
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

From a [moi 2.0.0-beta.1](https://github.com/moi-meta/moi/blob/v2.0.0-beta.1/docs/testing.md#testing-an-app) checkout, run `moi test --suite package-probe --source ../moi-spectrum`. This builds a temporary release from the local package and runs [the probe](tests/probe/main.moi) with the SDK’s expectations.

## Public API

Select a call for its parameters, return value, examples and source. For local help use `moi api list moi-spectrum`.

### `moi-spectrum`

`(import moi-spectrum:spectrum)`

| Call | Purpose |
| --- | --- |
| [`(spectrum/hsv->rgb hue saturation value)`](https://moi-meta.github.io/moi/v2.0.0-beta.1/#moi-spectrum@5.0.0/hsv-%3Ergb) | Convert integer hue in degrees and integer saturation and value percentages (0–100) to RGB. |

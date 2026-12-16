# moi-spectrum

Convert HSV to packed RGB with a small native plugin for moi. It uses ABI 1 on Windows x64, Android arm64-v8a and Android x86_64. There are no additional binaries or permissions.

```sh
moi add moi-spectrum@2.0.0
```

```scheme
(import moi-spectrum:spectrum)
(spectrum/hsv->rgb 180 100 100)  ; #x00ffff
(spectrum/hsv->rgb -60 100 100)  ; #xff00ff
```

Call `hsv->rgb` in a running app. Hue wraps at 360 degrees. Saturation and value are integer percentages from 0 to 100. The result is a packed `#xRRGGBB` integer.

## Compatibility

Version 2 renames the package and library from `spectrum` to `moi-spectrum`. The conversion API and ABI 1 implementation still support moi 0.24.0 through 0.x. Remove a direct old pin after migrating its callers. [moi-swatches](https://github.com/moi-meta/moi-swatches) 3.0.0 depends on this version. Old releases remain available to locked applications.

Run `moi publish . --output out` to validate and package the source locally. See [LICENSE](LICENSE) for terms.

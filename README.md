# Spectrum

Convert HSV to packed RGB with a small native plugin for moi. It uses ABI 1 on Windows x64, Android arm64-v8a and Android x86_64. There are no additional binaries or permissions.

```sh
moi add spectrum@1.0.1
```

```scheme
(import (spectrum))
(hsv->rgb 180 100 100)  ; #x00ffff
(hsv->rgb -60 100 100)  ; #xff00ff
```

Call `hsv->rgb` in a running app. Hue wraps at 360 degrees. Saturation and value are integer percentages from 0 to 100. The result is a packed `#xRRGGBB` integer.

## Compatibility

This release moves distribution to GitHub Releases and preserves the 1.0.0 implementation and SDK range, moi 0.24.0 through 0.x. The [Swatches](https://github.com/moi-meta/swatches) controls and the [Palette example](https://github.com/moi-meta/moi/tree/main/examples/palette) use Spectrum.

Run `moi publish . --output out` to validate and package the source locally. See [LICENSE](LICENSE) for terms.

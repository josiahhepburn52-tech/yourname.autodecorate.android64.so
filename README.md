# Auto Decoration

Auto Decoration is a Geometry Dash editor mod for Geode. Select blocks, choose an art style, and decorate the exposed edges, corners, fill areas, glow, and backdrop.

## Package

This repository currently preserves the distributed package:

- `yourname.autodecorate.geode`
- `mod.json`
- `about.md`
- `changelog.md`
- `logo.png`
- `support.md`

The uploaded package does not include C++ source or a compiled platform binary. It should not be treated as a source distribution.

## Android build requirement

The screenshot error means the Geode package is missing a platform binary. Geode expects an Android 64-bit shared library named:

```text
yourname.autodecorate.android64.so
```

This repository currently preserves the distributed package. A valid Android build also requires the Geode SDK and this mod's C++ implementation; rebuilding from `mod.json` descriptions alone cannot produce a loadable `.so`.

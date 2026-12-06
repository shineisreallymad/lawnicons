# Colorful rounded-square icon fork

This fork changes the generated adaptive icons globally; it does not edit the source SVG collection.

- Adaptive icon background: `#202020` (dark charcoal).
- Foreground inset: 18% (larger glyph than upstream's 32% inset).
- SVG paths receive a filename-based brand colour for the included common brands.
- The generated monochrome layer is omitted so launchers do not replace the brand colours with a themed monochrome rendering.
- Unmapped icons use `#F2F2F2`.

Important: most Lawnicons source SVGs contain monochrome path geometry, not original brand artwork. This processor can colour an entire icon with one brand colour, but it cannot reconstruct multi-colour logos, gradients, or missing brand shapes. Add entries to `brandColors` in `SvgFilesProcessor.kt` for more filename mappings. Android adaptive-icon backgrounds are masked by the launcher, so the exact corner radius is controlled by the launcher/device rather than hard-coded into each adaptive icon.

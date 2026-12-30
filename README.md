# wang-ocr

English | [简体中文](README-CN.md)

OCR front-end primitives for Wang, built on `wang-bytes`.

## Features
- `Grayscale(rgbHex, w, h)`, `Invert(grayHex)`
- `Otsu(grayHex)`, `Threshold(grayHex, t)`
- `Components(binHex, w, h, minArea)` (4-connected boxes)
- `SortReadingOrder(boxes)`
- `Components8(binHex, w, h, minArea)` (8-connected components for glyph extraction)
- Bitmap glyph recognition: `Glyphs.GlyphBitmap(ch)` / `GlyphTemplate(ch)` (0-9, A-Z 5x7 templates), `NormalizeGlyph(binHex, w, box)`, `ClassifyGlyph(norm)` (Hamming nearest template), `RecognizeBoxes(binHex, w, boxes)`, `Recognize(rgbHex, w, h, threshold)` (auto ink polarity, multi-line + space grouping)

Scope: preprocessing/layout plus a built-in 5x7 Latin/digit bitmap template classifier for clean, axis-aligned glyphs. Handwriting, arbitrary fonts, CJK and scene text require a pluggable external model/engine; `Recognize` returns uppercase A-Z/0-9 and whitespace/newlines only.

## Test
```bash
wang test tests/Ocr.test.wang
wang test --native tests/Ocr.test.wang
```

## Resources

- `src/resources/manifest.json`, `presets.json`; `src/Resources.wang`: `ManifestJson`, `ValidateManifest`, `ParsePresets(text)`, `ValidateImage(rgbHex, w, h)`
- `tests/resources/glyph.rgb.hex` loaded via `io.read_all`; covered by `tests/Resources.test.wang`

Current canonical source entry `src/Ocr.wang`; exact v3 lock ByteCodec e5fda831 and WangJson2251a7d, normal named-source installation. Focused stock0 VM/native each 5/5 on b7c9 primary compiler.

Checked image geometry: positive dimensions, exact 2/6 hex characters per pixel, actual buffer length checked in int64 before index/area narrowing or allocation. Invalid geometry or hex returns empty output/validation error; invalid MinArea preset above int32 rejects. `OtsuHistogram(ReadOnlyList<int64>)` accepts exactly 256 nonnegative counts, bounded to one representable gray buffer (1,073,741,823 pixels), and compares exact wide score limbs without overflow; invalid histograms return -1. Tiny actual 1-billion virtual count witness uses 256 entries, no large image. Not a full OCR engine.

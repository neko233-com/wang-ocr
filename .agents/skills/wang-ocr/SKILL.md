---
name: wang-ocr
description: "Use minimal bitmap OCR preprocessing, component detection and glyph classification."
---

<!-- wang-library-agent-skill:v1 -->
# wang-ocr

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-ocr`, manifest version `0.3.0`, entry `src/Ocr.wang`.
- Source revision: `4e9f73fcc2444739288acd9d9fc007d41ccf4480` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: ByteCodec, WangJson. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Ocr.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Ocr = { git = "https://github.com/neko233-com/wang-ocr", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Ocr;`. Do not silently update an existing lock.

## Choose the API

`Grayscale`, `Otsu`, `Threshold`, `Components8`, `Recognize`

- Specify dimensions and bounds, use tiny image fixtures, inspect components then recognition result.

## Boundaries

- Template glyph OCR subset, not general multilingual/document OCR or high-accuracy AI recognition.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Ocr.test.wang`, `tests/Resources.test.wang`.
- Example from repo root: `wang test tests/Ocr.test.wang --strict -j 1` and `wang test tests/Ocr.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Canonical current exact v3 lock: ByteCodec `e5fda831df8bcdfb8f518cdf58fb2223ad042fce`, WangJson `2251a7db0924db050484e8675f1cb55cd154744f`. Keep distribution origins and current Pascal aliases; normal exact install only. No native codec/system OCR dependency.

Use `CheckedPixelCount` before raw image operations; invalid geometry/hex or fabricated region rejects before allocation. `OtsuHistogram` validates 256 counters and compares exact wide score; virtual count proof is not huge image throughput. Current affected VM/native8/8 stock0 b7c9.

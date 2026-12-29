---
name: wang-ocr
description: "Use minimal bitmap OCR preprocessing, component detection and glyph classification."
---

<!-- wang-library-agent-skill:v1 -->
# wang-ocr

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-ocr`, manifest version `0.3.0`, entry `src/lib.wang`.
- Source revision: `4e9f73fcc2444739288acd9d9fc007d41ccf4480` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: bytes, wjson. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `ocr = { git = "https://github.com/neko233-com/wang-ocr", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import ocr;`. Do not silently update an existing lock.

## Choose the API

`Grayscale`, `Otsu`, `Threshold`, `Components8`, `Recognize`

- Specify dimensions and bounds, use tiny image fixtures, inspect components then recognition result.

## Boundaries

- Template glyph OCR subset, not general multilingual/document OCR or high-accuracy AI recognition.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Ocr.test.wang`, `tests/Resources.test.wang`.
- Example from repo root: `wang test tests/Ocr.test.wang --strict -j 1` and `wang test tests/Ocr.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

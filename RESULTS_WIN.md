# Word for Windows `convert_1000` Results (`RESULTS_WIN`)

Scored against the SHA-pinned **Word for Windows** reference PDFs in
[`osolmaz/neurotic_docx_bench-word-win`](https://huggingface.co/datasets/osolmaz/neurotic_docx_bench-word-win)
(`results/sets/convert_1000_win.csv`, **984 / 1,000** documents; 16 tracked-change documents
failed Word for Windows export deterministically across 2 attempts) using the unmodified
`neurotic_docx_bench` visual scorer (`score_folder_pair`, `dpi = 144`).

## Oracle provenance

- **Application:** Microsoft Word for Windows (Microsoft 365 Apps `16.0.20527.20150`, x64, `O365ProPlusRetail`)
- **Operating system:** Windows 25H2 (build `26200.9457`), active printer `Microsoft Print to PDF`
- **Export mode:** `ExportAsFixedFormat` with all markup shown (`export-2-markup`, matching Word's default Save as PDF)

## Headline scores (`convert_1000_win`, `n = 984`)

| Converter | Fonts | Converted | Failed / Timeout | Convert time | Overall Mean | Overall Median | `clean` (442) | `tracking_without_comments` (427) | `with_comments_clean` (26) | `with_comments_tracking` (89) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **F-Office** (`main` pre-`v0.6.0`, `foffice convert --to pdf`, defaults) | Windows + Office (`--fonts`) | `984 / 984` | `0 / 0` | `46.3 s` (6 jobs) | **84.57** | **89.24** | **97.01** (med `98.93`) | **75.45** (med `78.70`) | **67.40** (med `78.58`) | **71.52** (med `75.56`) |

> **Snapshot note:** This preliminary F-Office row was measured on a pre-`v0.6.0` `main`
> build (prior to comment-fill placement `#3497`, theme text-outline colors `#3498`, and
> Thai/SEA fallback rows `#3499`). It will be updated once `v0.6.0` is tagged, alongside
> additional converters run on the same Windows oracle set.

## Reproducing

See [`docs/WORD_WINDOWS.md`](docs/WORD_WINDOWS.md) for the exact download command,
`bench.word-win.yaml`, and scoring steps.

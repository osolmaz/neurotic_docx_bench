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
| **[F-Office `v0.6.0`](https://github.com/osolmaz/f-office/releases/tag/v0.6.0)** (`foffice convert --to pdf`, defaults) | Windows + Office (`--fonts`) | `984 / 984` | `0 / 0` | `19.2 s` (14 jobs) | **84.65** | **89.44** | **97.18** (med `98.94`) | **75.48** (med `78.70`) | **67.40** (med `78.58`) | **71.52** (med `75.56`) |

## Other `v0.6.0` tracks (for reference)

- **`bombs` (48 public hostile-input cases):** **97.9** CLI (`98.2` across all 55) and **97.9** MCP (`98.2` across all 55); only `S5` scores `0` because F-Office matches Word for Windows's `0.1 in` minimum page size.
- **`redline_1000` (547 readable pairs, semantic accept/reject):** **0 refused**, `533` judged, **497 accept**, **498 reject**, **473 both hold** (matching Word's `478`).

## Reproducing

See [`docs/WORD_WINDOWS.md`](docs/WORD_WINDOWS.md) for the exact download command,
`bench.word-win.yaml`, and scoring steps.

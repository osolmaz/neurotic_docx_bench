# Word for Windows Oracles (`convert_1000`)

This branch adds a **Word for Windows** oracle set for `results/sets/convert_1000.csv`,
using the unmodified `neurotic_docx_bench` visual scorer (`dpi: 144`).

## Why a Word for Windows oracle?

Upstream `convert_1000` pins reference PDFs rendered by **Word for Mac**. Word for Windows
differs visibly from Word for Mac on tracked-change documents (formatting balloons,
markup-area page scaling, author colors, and Windows system/Office fonts). Converters that
match Word for Windows faithfully are penalized on tracked-change documents when scored
against Word for Mac PDFs.

## Oracle dataset

- **Hugging Face dataset (public, ODC-By 1.0):**
  <https://huggingface.co/datasets/osolmaz/neurotic_docx_bench-word-win>
- **SHA-pinned set manifest in this branch:** [`results/sets/convert_1000_win.csv`](../results/sets/convert_1000_win.csv)
- **Word for Windows results table:** [`RESULTS_WIN.md`](../RESULTS_WIN.md)
- **Word build:** Microsoft 365 Apps `16.0.20527.20150` (x64, `O365ProPlusRetail`)
- **Operating system:** Windows 25H2 (build `26200.9457`), active printer `Microsoft Print to PDF`
- **Export mode:** `ExportAsFixedFormat` with all markup shown (`export-2-markup`, matching Word's default Save as PDF)
- **Coverage:** **984 / 1,000** documents rendered (`252.9 MiB` total; 16 tracked-change documents failed Word for Windows export deterministically across 2 attempts).

| State | Rendered | Word export failed | Total |
|---|---:|---:|---:|
| `clean` | 442 | 0 | 442 |
| `tracking_without_comments` | 427 | 9 | 436 |
| `with_comments_clean` | 26 | 0 | 26 |
| `with_comments_tracking` | 89 | 7 | 96 |
| **All** | **984** | **16** | **1,000** |

## Reproducing locally

1. Download the Word for Windows oracle PDFs:

   ```sh
   hf download osolmaz/neurotic_docx_bench-word-win --repo-type dataset --local-dir corpus/word-win
   ```

2. Link or copy the source `.docx` directories (`<state>/docx/`) from
   `arthrod/neurotic_docx_bench-fixtures` alongside `corpus/word-win/word/<state>/pdf/`.

3. Run `bench docx-to-pdf` with `--config bench.word-win.yaml` (or score candidate PDF folders
   directly with `neurotic_docx_bench.docx_to_pdf.score_folder_pair` at `dpi=144`).

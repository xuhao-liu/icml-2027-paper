# ICML 2027 manuscripts

Private drafts from 30 December 2026. [Experiment code and results](https://github.com/xuhao-liu/icml-2027-code).

| Manuscript | PDF | LaTeX |
| --- | --- | --- |
| What Is One Replay Worth? Signed Errors Against Search for Humanoid Motion Commands | [27 pages](humanoid-replay/main.pdf) | [r2](humanoid-replay/main.tex) |
| How Many Random Draws Match One Informed Step? A Counting Law for Best-of-N Search | [23 pages](selection-law/main.pdf) | [source](selection-law/main.tex) |

## Build

Run `tectonic -X compile main.tex` inside either manuscript directory. Each contains the figures, bibliography and style files for its draft. Tectonic may need to download standard TeX packages on its first run.

Both PDFs are the original anonymous drafts. A clean rebuild of each produced the same page count and extracted text. The humanoid draft still uses the ICML 2026 style, while the counting law uses the 2027 style.

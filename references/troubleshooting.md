# SciFig Production Troubleshooting Matrix

Common real-world failure modes encountered during **publication-ready scientific figures, graphical abstracts, Nature/Science/Cell/IEEE DPI & column specs, and colorblind-safe vector schematics**, along with root causes and verified remedies.

| # | Observed Symptom | Root Cause | Verified Fix |
| :-: | :--- | :--- | :--- |
| 1 | **Illegible axis labels after journal column scaling** | Authoring at 300 mm wide with 10 pt text, then shrinking to 89 mm single column | Author canvas at exact final mm width (89 mm or 183 mm) and keep all text >= 6 pt. |
| 2 | **Red/green fluorescence or pathway encodings rejected by reviewers** | Inaccessible to ~8% of male readers with red-green color vision deficiency | Switch to Okabe-Ito (#0072B2, #E69F00, #009E73, #D55E00) or magenta/cyan/yellow palettes. |
| 3 | **Font substitution garbling Greek symbols (α, β, μ) in PDF** | Non-embedded system fonts in exported vector | Embed sans-serif fonts (Arial/Helvetica/Liberation Sans) or convert symbols cleanly in final vector PDF. |
| 4 | **Blurry rasterized diagrams rejected at production proofs** | Exporting schematics as 96 DPI screenshot PNG | Keep schematics in editable SVG/PDF vector format; rasterize micrographs only at >= 300 DPI. |
| 5 | **Inconsistent panel letters (A/b/C) and misaligned grids** | Assembling panels ad-hoc without a baseline grid | Use uniform bold 8–10 pt lowercase (Nature) or uppercase (Cell/Science) labels aligned to top-left corners. |
| 6 | **Excessive TIFF file size (> 100 MB) failing manuscript portal upload** | Uncompressed RGBA TIFF with hidden alpha channel | Flatten background to pure white RGB and enable lossless LZW compression. |

## Escalation Checklist

When an input still produces artifacts after applying the table above:
1. **Inspect the raw source** before any conversion — confirm it has not been re-compressed multiple times by messaging apps or social downloads.
2. **Isolate one variable at a time** — test a 5-second clip, single crop, or single icon before re-running a full batch.
3. **Cross-check delivery specs** against [SciFig Verification Methodology](https://scifig.ai/methodology) and test in the actual target player, slicer, browser, or print preflight tool.

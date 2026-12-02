# SciFig Parameters, Delivery Profiles & Preflight Reference

This reference documents objective engineering targets for **publication-ready scientific figures, graphical abstracts, Nature/Science/Cell/IEEE DPI & column specs, and colorblind-safe vector schematics** aligned with [SciFig Methodology](https://scifig.ai/methodology).

## 1. Core Specification Table

| Parameter | Target Value | Why It Matters |
| :--- | :---: | :--- |
| **Nature Column Widths** | `89 mm (1-col) / 183 mm (2-col)` | Max height 247 mm; Helvetica/Arial 5–7 pt |
| **Science (AAAS) Widths** | `55 mm (1-col) / 120 mm (1.5) / 175 mm (2-col)` | 600 DPI line art / 300 DPI halftone |
| **Cell Press Widths** | `85 mm (1-col) / 114 mm (1.5) / 174 mm (2-col)` | 1000 DPI pure line art / 300 DPI micrographs |
| **IEEE Column Widths** | `88.9 mm (3.5 in) / 181.9 mm (7.16 in)` | Embedded fonts required in PDF/EPS |
| **Minimum Stroke Weight** | `>= 0.5 pt (0.18 mm)` | Prevents hairlines disappearing in offset print |
| **Color Accessibility** | `Okabe-Ito / Viridis` | Zero red-green encoding for deuteranopia/protanopia compliance |

## 2. Preflight Inspection Command

Run this read-only command locally to measure baseline asset properties before processing:

```bash
identify -format "File: %f | %wx%h px | Resolution: %x x %y (%U) | Colorspace: %[colorspace] | Depth: %z-bit\n" "$1"
```

## 3. Recommended Delivery Profiles

### Profile A: Interactive Web & Mobile Delivery
- **Priority**: Fast first-frame load, universal browser compatibility (Chrome, Safari, Firefox, iOS), compact file size.
- **Guidance**: Enforce standard sRGB / `yuv420p` / UTF-8 / `viewBox` invariants and verify output size before publishing.

### Profile B: Studio / Editing Master
- **Priority**: Zero generation loss for downstream work in Figma, Blender, Premiere Pro, DaVinci Resolve, or print labs.
- **Guidance**: Export lossless or high-bit-depth intermediates (SVG (editable vector)) and defer lossy web compression to the very last pipeline stage.

### Profile C: Automated Batch Pipeline
- **Priority**: Reproducibility across 10–100+ files with deterministic naming and zero manual spot-fixing.
- **Guidance**: Validate every file with a preflight script, log pass/fail metrics to JSON, and quarantine outliers for manual inspection via [SciFig](https://scifig.ai).

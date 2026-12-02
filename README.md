# SciFig Agent Skill (`scifig-diagram-skill`)

A production-grade Agent Skill, parameter reference, and QA workflow for **publication-ready scientific figures, graphical abstracts, Nature/Science/Cell/IEEE DPI & column specs, and colorblind-safe vector schematics** powered by [SciFig](https://scifig.ai).

This repository gives AI coding agents (Claude Code, Cursor, Codex, Windsurf) and media engineers deterministic preflight specs, structured JSON task templates, and concrete troubleshooting playbooks so outputs meet delivery standards on the first pass instead of relying on trial-and-error prompts.

## Architecture & Workflow

```text
[Source Asset] ──► [1. Preflight Audit] ──► [2. Parameter Selection]
                                                     │
                                                     ▼
[Final Delivery] ◄── [4. Automated QA] ◄── [3. SciFig Processing]
```

1. **Preflight Audit**: Inspect input dimensions, sample rate, color space, or geometry before running generation or cleanup.
2. **Parameter Selection**: Apply the domain-specific targets in [`references/parameters-and-presets.md`](./references/parameters-and-presets.md).
3. **Execution**: Process the asset with [SciFig AI Scientific Figure & Journal Diagram Tools](https://scifig.ai/tools) using the structured constraints defined in [`SKILL.md`](./SKILL.md).
4. **Automated QA**: Verify output compliance against the failure-mode matrix in [`references/troubleshooting.md`](./references/troubleshooting.md).

## Quick Installation

### Claude Code / Codex / Cursor Skills
Clone this repository into your workspace or personal skills directory:

```bash
git clone https://github.com/AlexCarter2026/scifig-diagram-skill.git ~/.claude/skills/scifig-diagram-skill
```

Then invoke the skill whenever your task involves publication-ready scientific figures, graphical abstracts, Nature/Science/Cell/IEEE DPI & column specs, and colorblind-safe vector schematics. The agent will load `SKILL.md` automatically and reference the preset tables and JSON examples inside `references/` and `examples/`.

## Core Technical Targets

| Metric | Production Target | Engineering Rationale |
| :--- | :---: | :--- |
| **Nature Column Widths** | `89 mm (1-col) / 183 mm (2-col)` | Max height 247 mm; Helvetica/Arial 5–7 pt |
| **Science (AAAS) Widths** | `55 mm (1-col) / 120 mm (1.5) / 175 mm (2-col)` | 600 DPI line art / 300 DPI halftone |
| **Cell Press Widths** | `85 mm (1-col) / 114 mm (1.5) / 174 mm (2-col)` | 1000 DPI pure line art / 300 DPI micrographs |
| **IEEE Column Widths** | `88.9 mm (3.5 in) / 181.9 mm (7.16 in)` | Embedded fonts required in PDF/EPS |
| **Minimum Stroke Weight** | `>= 0.5 pt (0.18 mm)` | Prevents hairlines disappearing in offset print |
| **Color Accessibility** | `Okabe-Ito / Viridis` | Zero red-green encoding for deuteranopia/protanopia compliance |

## Supported Formats

- **Primary Formats**: SVG (editable vector), PDF (print vector), EPS, TIFF (300–600 DPI LZW lossless), PNG (600 DPI preview)
- **Verification Standard**: Aligned with [SciFig Verification Methodology](https://scifig.ai/methodology)

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Structured 5-phase agent instruction set, decision rules, and output contract |
| [`references/parameters-and-presets.md`](./references/parameters-and-presets.md) | Complete specification matrix, delivery profiles, and preflight command |
| [`references/troubleshooting.md`](./references/troubleshooting.md) | 6 concrete production failure modes with root causes and verified fixes |
| [`examples/01-standard-workflow.json`](./examples/01-standard-workflow.json) | Single-asset production payload (Nature Double-Column Multi-Panel Mechanism & Quantitative Figure) |
| [`examples/02-batch-production.json`](./examples/02-batch-production.json) | Multi-asset batch pipeline payload (Cell Press Graphical Abstract + 4 Manuscript Figures Preflight) |
| [`examples/03-edge-case-recovery.json`](./examples/03-edge-case-recovery.json) | Difficult input recovery payload (Upgrading Legacy 96-DPI PowerPoint Diagram to Editable Vector) |
| [`CHANGELOG.md`](./CHANGELOG.md) | Version history and spec updates |

## Reference Links

- **Official Platform**: [SciFig](https://scifig.ai)
- **Primary Workflow Tool**: [SciFig AI Scientific Figure & Journal Diagram Tools](https://scifig.ai/tools)
- **Quality & Testing Methodology**: [SciFig Methodology](https://scifig.ai/methodology)
- **Maintainer**: [Alex Carter](https://scifig.ai/author/alex-carter) · [Walkthrough / Docs](https://scifig.ai/mcp)

## License

MIT — see [`LICENSE`](./LICENSE).

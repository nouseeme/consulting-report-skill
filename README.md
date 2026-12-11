# Consulting Editorial Skills

Turn reports, filings, interviews, and spreadsheets into decision-ready one-page briefs, reporting articles, and presentation decks. Four portable agent skills and five offline reference guides cover research verification, argument structure, exhibit design, independent review, production, and final visual proofing.

| Skill | Skill ID | What it does |
| --- | --- | --- |
| [Editorial Report Studio](skills/produce-editorial-reports/SKILL.md) | `produce-editorial-reports` | Builds an evidence ledger, verifies sources, chooses a consulting framework, shapes the editorial narrative, and orchestrates review and delivery. Start here for an end-to-end report. |
| [Evidence Exhibit Design](skills/design-evidence-exhibits/SKILL.md) | `design-evidence-exhibits` | Compares chart candidates against the data and reader's question. Tests whether a waterfall reconciles, a sensitivity curve has a defensible baseline, or a qualitative matrix better explains the finding. |
| [Editorial Production](skills/render-editorial-deliverables/SKILL.md) | `render-editorial-deliverables` | Builds and renders A4 PDFs, reporting articles, editable PPTX decks, or Figma Design frames using the tools available on the host. |
| [Editorial Layout Review](skills/review-editorial-layout/SKILL.md) | `review-editorial-layout` | Visually inspects and refines rendered pages in three passes for hierarchy, analytical accuracy, and export defects. |

## How the skills work together

Start with **Editorial Report Studio** (`produce-editorial-reports`). It coordinates the full workflow across the other three skills and five bundled offline references:

1. **Research and verify** source material using [research-and-verification.md](skills/produce-editorial-reports/references/research-and-verification.md).
2. **Select a framework and storyline** using [consulting-frameworks.md](skills/produce-editorial-reports/references/consulting-frameworks.md).
3. **Design and verify exhibits** with `design-evidence-exhibits` alongside [chart-selection.md](skills/design-evidence-exhibits/references/chart-selection.md) and [financial-notation.md](skills/design-evidence-exhibits/references/financial-notation.md).
4. **Run an independent evidence-first review** of the first complete draft before finalizing layout using [independent-review.md](skills/produce-editorial-reports/references/independent-review.md). A fresh, isolated subagent interprets the exhibits before seeing the headlines, verifies sources and calculations, tests the issue tree and recommendation, and proposes replacement exhibits for unsupported claims. Hosts without isolated delegation mark independent review as pending and disclose it.
5. **Produce and render deliverables** with `render-editorial-deliverables` using the tools available on the host (for example, Chromium print-to-PDF, ReportLab, PptxGenJS, LibreOffice, or Figma when requested).
6. **Proof the final export** in three visual passes with `review-editorial-layout`.

All four skill definitions and all five reference guides are included and work offline. The host supplies its own execution tools (such as a PDF renderer and image viewer). Figma access is needed only for a Figma deliverable.

The framework and chart catalogs are starting points. Compare candidates against the decision, check their assumptions against the data, and test the strongest exhibit at its intended reading size. Stop when another method would add no new decision-relevant evidence.

## Install

These skills follow the portable Agent Skills format (`SKILL.md` plus bundled `references/`) and work across compatible agents (including Antigravity, Claude Code, Codex, and Cursor). The `agents/openai.yaml` files provide optional UI metadata for OpenAI/Codex hosts and are safely ignored by other agents.

With Node.js 22.20 or later, run the following in your project and select the four skills and your agent. Use `npx skills check` and `npx skills update` for updates.

```sh
npx skills add nouseeme/consulting-report-skill
```

### Manual installation

Clone this repository (or extract an archive of it) and copy all four folders inside `skills/` into your agent's skills directory. Keep each skill folder intact—including its `references/`, `agents/`, and `assets/` subdirectories.

| Agent | One project | All local projects |
| --- | --- | --- |
| Codex, Cursor, or agents using `.agents/` | `.agents/skills/` | `~/.agents/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |

**macOS / Linux** (from the repository root):

```sh
# Codex / Cursor / .agents-compatible hosts (use ~/.claude/skills for Claude Code)
mkdir -p ~/.agents/skills
cp -R ./skills/* ~/.agents/skills/
```

**Windows (PowerShell)** (from the repository root):

```powershell
# Codex / Cursor / .agents-compatible hosts (use ".claude/skills" for Claude Code)
$destination = Join-Path $HOME ".agents/skills"
New-Item -ItemType Directory -Force $destination | Out-Null
Copy-Item -Path "./skills/*" -Destination $destination -Recurse -Force
```

These commands also update any existing copies of the four skills. For other Agent Skills hosts (such as Antigravity), import or copy each folder under `skills/` into that host's skills location. For a remote agent, commit or include the project-level skills folder in its checkout.

## Try it

> Use Editorial Report Studio (`produce-editorial-reports`) to turn these sources into a one-page A4 brief for the finance director. Lead with the pricing decision, test two possible explanations, and cite the source directly beneath each chart. Export a PDF and inspect the rendered page.

For an existing deck, ask **Evidence Exhibit Design** (`design-evidence-exhibits`) to rework one exhibit or **Editorial Layout Review** (`review-editorial-layout`) to inspect the exported pages. The host agent needs access to the source files and appropriate tools for the requested output. Visual proofing requires a renderer and image viewer. Figma delivery requires access to the target design file.

## Bundled and external references

### Bundled offline references

| Reference | Bundled with | Purpose |
| --- | --- | --- |
| [Consulting frameworks](skills/produce-editorial-reports/references/consulting-frameworks.md) | `produce-editorial-reports` | Brief modes (review, diagnostic, evaluative, strategic, compile/restyle), communication structures (Pyramid Principle, SCQA/SCR, MECE, adaptive seven-step problem solving), and analytical lenses. |
| [Research and verification](skills/produce-editorial-reports/references/research-and-verification.md) | `produce-editorial-reports` | Primary-source verification, calculation reconstruction, and headline-to-ledger traceability. |
| [Independent review](skills/produce-editorial-reports/references/independent-review.md) | `produce-editorial-reports` | Two-pass isolated subagent review: evidence-first exhibit reading followed by storyline and recommendation challenge. |
| [Chart selection](skills/design-evidence-exhibits/references/chart-selection.md) | `design-evidence-exhibits` | Zelazny's five message-to-comparison types, ten comparison questions, starting-point encodings, and worked exhibit choices. |
| [Financial notation](skills/design-evidence-exhibits/references/financial-notation.md) | `design-evidence-exhibits` | Scenario keys, variance definitions, units, and reconciliation rules for financial exhibits. |

`review-editorial-layout` also includes an offline critique for generic AI-style layouts and typography.

### External editorial references

- Use the Financial Times chart catalog when selecting a visual encoding: [FT Visual Vocabulary](https://github.com/Financial-Times/chart-doctor/blob/main/visual-vocabulary/README.md)
- Use consistent financial scenario and variance conventions across a report: [IBCS Standards](https://www.ibcs.com/standards/)
- Use the optional design critique for typography, hierarchy, and generic composition: [Impeccable](https://github.com/pbakaus/impeccable)

## Licensing

Copyright 2026 Noufal Rizka.

The original materials in this repository are licensed under the [Apache License, Version 2.0](LICENSE). Include the license when redistributing the pack or its adaptations.

Financial Times Visual Vocabulary and IBCS Standards are linked references. Impeccable is an optional upstream skill that can be installed separately. Each upstream work remains subject to its publisher's terms.

See [third-party notices and upstream licenses](THIRD_PARTY_NOTICES.md) for the scope of each external reference.

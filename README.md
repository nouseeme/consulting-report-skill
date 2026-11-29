# Consulting Editorial Skills

Turn reports, filings, interviews, and spreadsheets into decision-ready one-page briefs, reporting articles, and presentation decks. Four portable agent skills cover the argument, the exhibits, production, and the final visual proof.

| Skill | What it does |
| --- | --- |
| [Editorial Report Studio](skills/produce-editorial-reports/SKILL.md) | Builds an evidence ledger, chooses a consulting framework, and shapes the findings into an editorial narrative. Start here for a complete report. |
| [Evidence Exhibit Design](skills/design-evidence-exhibits/SKILL.md) | Compares chart candidates against the data. Tests whether a waterfall reconciles, a sensitivity curve has a defensible baseline, or a qualitative matrix better explains the finding. |
| [Editorial Production](skills/render-editorial-deliverables/SKILL.md) | Builds and renders PDFs, editable decks, or design frames using the tools available on the host. |
| [Editorial Layout Review](skills/review-editorial-layout/SKILL.md) | Reviews rendered pages in three passes for hierarchy, analytical accuracy, and export defects. |

## How the skills work together

Start with Editorial Report Studio. It calls on Evidence Exhibit Design for chart selection, Editorial Production for authoring and rendering, and Editorial Layout Review for the final proof. All four skill definitions and the framework reference are included. The host supplies its own tools, such as a PDF renderer and image viewer. Figma access is needed only for a Figma deliverable.

The framework and chart catalogs are starting points. Compare candidates against the decision, check their assumptions against the data, and test the strongest exhibit at its intended reading size. Stop when another method would add no new decision-relevant evidence.

A complete draft receives an [independent evidence and storyline review](skills/produce-editorial-reports/references/independent-review.md) before final layout. A fresh subagent interprets the exhibits before seeing the headlines, verifies sources and calculations, tests the issue tree and recommendation, and proposes a replacement exhibit for unsupported claims. Independent review requires a host capable of isolated delegation. Hosts without it identify the review as pending.

## Install

With Node.js 22.20 or later, run the following in your project and select the four skills and your agent. Use `npx skills check` and `npx skills update` for updates.

```sh
npx skills add nouseeme/consulting-report-skill
```

For manual installation, follow the steps below.


Copy the four folders inside `skills/` into the appropriate directory. Keep each folder intact, including the [consulting frameworks reference](skills/produce-editorial-reports/references/consulting-frameworks.md).

| Agent | One project | All local projects |
| --- | --- | --- |
| Codex or Cursor | .agents/skills/ | ~/.agents/skills/ |
| Claude Code | .claude/skills/ | ~/.claude/skills/ |

On Windows, open PowerShell in the extracted package folder. To install for Codex and Cursor, run:

```powershell
$destination = Join-Path $HOME ".agents/skills"
New-Item -ItemType Directory -Force $destination | Out-Null
Copy-Item -Path "./skills/*" -Destination $destination -Recurse -Force
```

For Claude Code, use `.claude/skills` in the first line. These commands update any existing copies of the four skills. For a remote agent, include the project-level folders in its checkout.

## Try it

> Use Editorial Report Studio to turn these sources into a one-page A4 brief for the finance director. Lead with the pricing decision, test two possible explanations, and cite the source directly beneath each chart. Export a PDF and inspect the rendered page.

For an existing deck, ask Evidence Exhibit Design to rework one exhibit or Editorial Layout Review to inspect the exported pages. The host agent needs access to the source files and appropriate tools for the requested output. Visual proofing requires a renderer and image viewer. Figma delivery requires access to the target design file.

## Research and editorial references

Editorial Report Studio uses a [research and verification workflow](skills/produce-editorial-reports/references/research-and-verification.md) to locate primary evidence, reconstruct calculations and trace published exhibits back to their sources.

The [local chart-selection guide](skills/design-evidence-exhibits/references/chart-selection.md) covers nine comparison questions and worked exhibit choices. The [local financial notation guide](skills/design-evidence-exhibits/references/financial-notation.md) covers scenarios, signs, units and reconciliation. Both are installed with Evidence Exhibit Design and work offline. The review skill also includes an offline layout critique.

- Use the Financial Times chart catalog when selecting a visual encoding. [FT Visual Vocabulary](https://github.com/Financial-Times/chart-doctor/blob/main/visual-vocabulary/README.md)
- Use consistent financial scenario and variance conventions across a report. [IBCS Standards](https://www.ibcs.com/standards/)
- Use the optional design critique for typography, hierarchy and generic composition. [Impeccable](https://github.com/pbakaus/impeccable)

## Licensing

Copyright 2026 Noufal Rizka.

The original materials in this repository are licensed under the [Apache License, Version 2.0](LICENSE). Include the license when redistributing the pack or its adaptations.

Financial Times Visual Vocabulary and IBCS Standards are linked references. Impeccable is an optional upstream skill that can be installed separately. Each upstream work remains subject to its publisher's terms.

See [third-party notices and upstream licenses](THIRD_PARTY_NOTICES.md) for the scope of each external reference.

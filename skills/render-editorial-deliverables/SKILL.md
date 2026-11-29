---
name: render-editorial-deliverables
description: Build and render print briefs, articles and editable decks for editorial visual review. Use when a reporting agent needs a portable production path or a host lacks dedicated PDF, presentation or design skills.
---
# Editorial Production

Choose the route according to the deliverable and the tools actually available. Keep the source editable during revision. Inspect the exported file with review-editorial-layout. An installed native PDF, presentation, spreadsheet or design skill can supply a better renderer or authoring surface. This workflow can also run with ordinary local tools.

| Output | Production path | Verification |
| --- | --- | --- |
| A4 page or article | Use a print layout engine such as HTML/CSS with Chromium print-to-PDF, or ReportLab. Set physical page size and margins, embed available fonts, draw exact charts from checked data as vector graphics, and group figure, caption and source across page breaks. | Read page count and dimensions with pdfinfo or an equivalent. Render every page using pdftoppm or PyMuPDF. Inspect at page and reading sizes. Check selectable text, glyphs and links. |
| Editable deck | Build a PPTX using native PowerPoint elements or a library such as PptxGenJS. Keep narrative text, chart labels and tables editable; use native charts with source values where the format supports the encoding. Set the slide aspect ratio before measuring text. | Open or render with PowerPoint or LibreOffice Impress. Compare exported slides against the editable version for reflow, cropped marks and replaced fonts. |
| Figma Design canvas | When requested and available, create frames at the intended aspect ratio, apply reusable type styles, group each figure with its source and retain individual layers. Export the requested frame. | Inspect the actual exported file. Verify physical page size when assembling an A4 PDF; a pixel aspect ratio alone does not set print dimensions. |

For source spreadsheets, preserve period headers, formulas, cell units and hidden denominator assumptions. Use a spreadsheet reader or application that supports the source format. Check cached values against independent calculations when needed. Render chart marks from verified numbers. Keep private data local unless the user authorizes transmission.

Discover executable tools and fonts before committing to a route. Prefer an existing compatible renderer. If an editable deliverable or visual inspection is impossible on the host, identify the missing capability and distinguish any interim artifact from the requested output.

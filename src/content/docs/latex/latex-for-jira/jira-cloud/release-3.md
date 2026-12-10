---
title: "Release 3 preview"
---

Release 3 is the Forge-hosted renderer tested for LaTeX Math for Jira Cloud. This preview describes what changes when your site receives the new renderer.

## Read and edit existing equations

Open an issue that already contains a formula and select **LaTeX**. The panel reads the saved source from the same **LaTeX text** field after a supported Connect upgrade. Select **Edit** to change a formula, then **Save** and reload the issue to check the result.

MathJax now renders each equation inside an Atlassian Forge function. Matrices, determinants and annotated expressions keep their complete SVG output. Wide equations can be scrolled horizontally in the panel.

Each equation has a separate LaTeX context. If several equations use a custom command, define it inside each equation that uses it. The [usage guide](../usage/#write-several-equations-in-release-3) includes an example.

## Where formulas go

Jira stores the field source. The Forge function receives the formula and display mode and returns an SVG image to the panel. See the [Release 3 privacy notice](../release-3-privacy/) for recovery data and diagnostics. Rendering in summaries, descriptions and comments uses the separately installed [browser extension](../usage-with-browser-extension/).

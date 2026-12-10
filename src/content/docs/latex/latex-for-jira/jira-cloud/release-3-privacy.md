---
title: "Release 3 privacy notice"
---

This notice covers the **LaTeX** issue panel and **LaTeX text** field in the Release 3 preview of LaTeX Math for Jira Cloud. If your site runs Release 2, see its [US renderer and retention details](../privacy-policy/).

## Formula processing and storage

When you open the panel, Jira supplies the saved formula and its display mode to the app. MathJax runs in an Atlassian Forge function and returns an SVG image. Formula rendering stays within Atlassian. The function processes each equation independently and keeps no persistent cache of rendered images.

Jira stores formula source in the custom field. The app can also keep a recovery copy in Jira issue properties so the panel can reload a saved edit. Jira controls issue retention. Fulstech operates no separate storage region or deletion schedule for these copies.

## Access and diagnostics

The panel checks the current user's permission to browse the issue before reading its app data. Saving also requires permission to edit the issue in its current workflow status. On a failure, the app may write the Jira issue ID, field ID, response status and exception details to Forge logs. The renderer has no routine formula or SVG logger. The app uses no external logging service for this panel.

## Customer agreements and support

Fulstech does not currently offer a customer Data Processing Agreement for this app. For questions about these terms, retention or your installation, contact [Fulstech support](mailto:support@fulstech.com). You can describe a problem without including the formula or issue contents.

The optional [browser extension](../usage-with-browser-extension/) renders math on other Jira surfaces and is distributed separately.

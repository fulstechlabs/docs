---
title: "Release 2 privacy notice"
---

This notice covers the Forge issue panel and app field in Release 2 of LaTeX Math for Jira Cloud.

## What happens to a formula

Jira stores the source in the **LaTeX text** field. The app may also keep a recovery copy in Jira issue properties so the panel can reload a saved change. Your Jira permissions control access to the issue. The panel checks your permission to browse the issue before reading and your permission to edit it in its current workflow status before saving.

To display an equation, Forge sends the formula source and display mode over HTTPS to Fulstech’s renderer on Google Cloud Run in the United States. A formula can contain any text the user entered. The request includes a signed Forge invocation token. The renderer returns an image for the panel.

Each renderer instance can cache up to 256 recent results in memory. A cached entry expires when it is evicted or the instance shuts down. There is no fixed time limit. The app does not offer a choice of rendering region.

## Operational logs

On errors, Forge may log Jira issue and field identifiers, response status and exception details. Google Cloud records request metadata. The Google Cloud project's default log bucket retains entries for 30 days and its required audit-log bucket retains entries for 400 days. Those periods apply to the log buckets. The formula field follows Jira's retention controls.

## Contact

For privacy or data-handling questions about this release, contact [Fulstech support](mailto:support@fulstech.com). Include the app name and the information you need. You can ask about data handling without sending the contents of an issue or formula.

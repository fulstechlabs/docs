---
title: "Release 2 privacy notice"
---

Fulstech, Inc. provides LaTeX Math for Jira Cloud. This notice applies to the issue panel and app field on sites running Release 2 (Forge). The separate browser extension has its own data flow. A Jira administrator can check the installed app version in **Manage apps**. Sites on Connect 1.x can consult the [Fulstech policy linked for that release](../../../../privacy-policy/).

## What happens to a formula

Jira stores the source in the **LaTeX text** field. The app may also keep a recovery copy in Jira issue properties so the panel can reload a saved change. Your Jira permissions control access to the issue. The panel checks your permission to browse the issue before reading and your permission to edit it in its current workflow status before saving.

To display an equation, Forge sends the formula source and display mode over HTTPS to Fulstech’s renderer on Google Cloud Run in the United States. A formula can contain any text the user entered. The request includes a signed Forge invocation token. The renderer returns an image for the panel.

Each renderer instance can cache up to 256 recent results in memory. A cached entry expires when it is evicted or the instance shuts down. There is no fixed time limit. The app does not offer a choice of rendering region. For customers in the European Economic Area (EEA), rendering transfers formula content to the United States.

Uninstalling the app does not trigger an immediate purge of the renderer cache. Entries follow the same eviction and instance shutdown rules after uninstall. Fulstech does not offer a custom retention period. Your Jira administrator manages the issue data and its retention in Jira.

## Operational logs

Under this notice, the app excludes end-user data from its logs. Fulstech does not process or store end-user data in logs outside Atlassian or share logs containing end-user data with third parties. Saving a field and rendering an equation do not require log sharing.

Google Cloud records operational metadata for renderer requests, such as the endpoint and HTTP response status. Forge sends the formula in the HTTPS request body so the renderer can generate the equation image.

The Google Cloud project's default log bucket retains entries for 30 days and its required audit-log bucket retains entries for 400 days.

## Customer agreements and international transfers

Fulstech does not offer a customer Data Processing Agreement (DPA) for this app. Fulstech has no GDPR-approved transfer mechanism in place for this app’s transfers from the EEA to the US. Customers evaluating the app can use this information to check their requirements before sending formulas for rendering.

## Contact

For privacy or data-handling questions about this release, contact [Fulstech support](mailto:support@fulstech.com). Include the app name and the information you need. You can ask about data handling without sending the contents of an issue or formula.

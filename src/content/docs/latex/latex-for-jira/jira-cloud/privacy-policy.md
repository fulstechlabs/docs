---
title: "Release 2 privacy notice"
description: "How LaTeX Math for Jira Cloud handles formula source, rendered equations and operational logs in its Forge release."
---

This policy explains how Fulstech, Inc. handles information when you use the **LaTeX text** field and **LaTeX** issue panel in Release 2 of LaTeX Math for Jira Cloud. A Jira administrator can check the installed version in **Manage apps**. Sites running Connect 1.x can refer to the [policy for that release](../../../../privacy-policy/). The separate browser extension has its own data flow.

## Information the app processes

| Information | Purpose | Location or recipient |
| --- | --- | --- |
| Formula source in the LaTeX text field | Save your work and reopen it for editing | Your Jira issue. The app may also keep a recovery copy in Jira issue properties. |
| An individual formula and its inline or block display mode | Render the equation when you view it in the panel | Fulstech’s renderer on Google Cloud Run in the United States |
| Rendered equation image | Display the equation and reuse a recent result | Returned to the panel and cached in the renderer’s memory |
| Issue and field identifiers, response status and exception details | Diagnose errors when the app reads or saves a field | Forge logs |
| Request metadata, such as the renderer request path and response status | Monitor renderer requests | Google Cloud Logging |

## External rendering service

When you open the panel to view an equation, Forge sends the formula and display mode in the body of an HTTPS request. The request carries a signed Forge invocation token. The renderer reads the source and returns an image to display in Jira. Any personal or confidential text entered inside a formula travels with it. The render handler does not routinely write the request body to logs.

## Permissions and access

The panel checks your permission to browse the issue before it reads the field or its recovery copy. To save a change, you need permission to edit the issue, and its current workflow status must allow editing.

## Data residency and international transfers

The renderer runs in the United States. Customers cannot select a different rendering region. For customers in the European Economic Area (EEA), viewing an equation in the panel transfers its source to the United States.

Fulstech does not offer a customer Data Processing Agreement (DPA) for this app. Fulstech has no GDPR-approved transfer mechanism in place for the app’s transfers from the EEA to the United States.

## Retention and deletion

- **Jira field and recovery data.** Your Jira administrator manages issue data under your site’s retention controls.
- **Rendered equations.** Each renderer instance can hold up to 256 recent results in memory. A result stays there until it is evicted or the instance shuts down. Uninstalling the Jira app does not trigger an immediate purge. There is no fixed maximum time or customer-configurable retention period.
- **Google Cloud logs.** The project’s default log bucket retains entries for 30 days. Its required audit-log bucket retains entries for 400 days. Each period applies to entries in that bucket.

## Privacy requests and contact

For questions about a formula or a privacy request, contact [support@fulstech.com](mailto:support@fulstech.com) or use the [Fulstech support portal](https://fulstech.atlassian.net/servicedesk/customer/portals). Include the app name and describe what you need. You can make the request without including your formula or issue contents.

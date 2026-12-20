---
title: "Set up fields and check an upgrade"
description: "Choose the right Jira field, verify permissions and check existing diagrams before and after a Connect upgrade."
---

This guide is for Jira administrators preparing **Mermaid for Jira Cloud Release 2**. Start with a representative work type and a work item that you can safely edit.

## Choose the field

| Field | Use | Edit location |
| --- | --- | --- |
| **UML text** | Source used by the panel and diagram search. This is the field carried forward from Connect. | **UML Diagrams** or the Jira field editor on Forge |
| **Mermaid UML** | Optional, separate source for additional diagrams in the panel | Jira **Details** |

Use **UML text** first. A second field is unnecessary for multiple diagrams. Never copy all your source to **Mermaid UML** just to upgrade.

## Set up a new site

1. Confirm the app is installed and licensed. In Jira administration, find the app's existing **UML text** custom field.
2. Check that its context covers the project and work type. In company-managed projects, associate the field with the applicable screens and check that the field configuration leaves it visible.
3. Check the work item layout. In team-managed projects, check the fields available for that work type separately. Do not assume that changing a shared screen enables the field there.
4. With a user who can browse and edit the work item, follow [Create and edit diagrams](../forge-successor/). Save, close and reopen the work item to verify persistence.

Users need access to the work item to read its diagrams. Editing also depends on Jira edit permission and field availability. Opening the panel does not grant extra permissions.

## Upgrade an existing Connect site

Before an upgrade, record the field ID, context and work type. Keep a safe copy of the original source from a representative work item, plus the expected diagram count and a saved search that finds it. Follow your organization's rules for storing test data.

1. Use the update for the existing Marketplace app on the same Jira site when it becomes available. Keep the Connect installation and field in place until Jira performs the upgrade.
2. Wait for Jira to finish field migration. Before editing, check the original **UML text** field ID and compare the text and diagram count with your copy. Colors and spacing may differ.
3. On the test item, change one label, save and reopen it. Confirm the other block is intact. Restore the original label.
4. Check the saved filter and [review differences in search and CSV](../search/) before rolling out shared reports.

If the original field is missing or appears empty after migration, stop editing. Check context, screens and permissions. Keep the original field and contact [support](../support/) before uninstalling, creating a replacement or importing data.

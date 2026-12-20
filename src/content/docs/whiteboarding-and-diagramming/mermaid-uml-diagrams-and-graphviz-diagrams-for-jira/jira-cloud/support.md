---
title: "Troubleshooting and support"
description: "Resolve missing fields, invalid diagrams, save conflicts and search problems in Mermaid for Jira Cloud."
---

Check whether your site uses [Connect](../usage/) or [Release 2 on Forge](../forge-successor/) before comparing menus and field names.

## The panel or Edit button is missing

Open a work item and look for **UML Diagrams** under **View app actions**. Ask an administrator to check the app license, your permission to edit this item and the [field setup](../administration/). If the panel says **Invalid license status for UML add-on**, have a site administrator verify the app subscription.

If a field disappears during an upgrade, wait for Jira to finish, then compare the original field ID and context. Avoid entering replacement data until you locate the existing source.

## No diagram appears

Open the source editor. Check for a pair of `{uml}` markers around each diagram and a valid first line such as `graph LR` or `sequenceDiagram`. Remove Markdown fences. Try the [small example](../overview/) on a separate test item before changing shared content.

On Forge, inspect the failing block independently. A valid block can still render when another contains a syntax error.

## A save conflicts with another edit

Copy your draft to a safe location before leaving the editor. Cancel, reopen the current Jira value and merge your change with the new text. Check the other blocks before saving.

When you clear **Mermaid UML**, the panel may change before Jira Details finishes refreshing. Check which field supplied the diagram. Reopen the work item if the status still looks stale.

## Search or CSV looks different

For missing words, arrow searches and encoded characters, see [Search and export diagram text](../search/).

## Contact support

Use the [Fulstech support portal](https://fulstech.atlassian.net/servicedesk/customer/portals). Include the app version, project type, affected field, steps, expected result and exact error. A short example with invented labels or a redacted screenshot helps. Remove passwords, tokens, cookies, private issue text and unrelated personal data.

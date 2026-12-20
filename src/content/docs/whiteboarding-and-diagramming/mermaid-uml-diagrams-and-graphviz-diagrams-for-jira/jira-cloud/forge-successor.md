---
title: "Create and edit diagrams on Forge"
description: "Use UML Diagrams to save two related diagrams and change one without replacing the other."
---

On **Mermaid for Jira Cloud Release 2**, use the panel to keep a workflow and a sequence diagram together. If you use Connect, follow the [Connect instructions](../usage/).

You need an active app license, an editable Jira work item and access to **UML text**. If the field is missing, ask an administrator to [check the field setup](../administration/).

## Save your first diagram

1. Open a test work item with an empty **UML text** field.
2. Under **View app actions**, select **UML Diagrams**. If the panel is already open, use it directly.
3. Choose **Edit**. If you see **Edit UML text**, that button opens the same field.
4. Paste the block below and choose **Save**.

```text
{uml}
graph LR
  Draft --> Review --> Approved
{uml}
```

The panel draws three boxes from left to right. Change the last label to `Verified` and save. The panel updates without a manual refresh. Change it back to `Approved` before continuing.

## Add a second diagram

Reopen **Edit**, leave the first block in place and append this block below it. Each diagram needs its own opening and closing `{uml}` lines. Paste the text without Markdown code fences.

```text
{uml}
sequenceDiagram
  Jira->>Connect: Read source
{uml}
```

![The source editor with two separate blocks and the Save and Cancel buttons](../../../assets/mermaid-jira-r2-editor.jpg)

*The editor contains both diagrams. Replacing everything here would also replace the flowchart.*

Choose **Save**. Verify that both diagrams appear, then reopen the editor to check the stored text. Choose **Cancel** to leave it unchanged. You can now [find the arrow in Jira search results](../search/#find-an-arrow-or-a-phrase).

## When two fields contribute diagrams

If **Mermaid UML** also contains text, its diagrams appear alongside those in **UML text**. **Edit UML text** changes only the first field. To change the others, open **Mermaid UML** in Jira **Details**.

![The panel displays a third Build to Release diagram and an Edit UML text button](../../../assets/mermaid-jira-r2-native.jpg)

*Here the lower Build → Release flow comes from the separate Mermaid UML field.*

To remove that flow, check its source first. Clear the **Mermaid UML** field and save only if you intend to remove every block in that field. Allow a few seconds for the panel and Details to catch up. The other two diagrams stay in **UML text**.

For drawing syntax, see the [Mermaid diagram reference](https://mermaid.js.org/intro/). For invalid blocks or concurrent edits, see [Troubleshooting](../support/).

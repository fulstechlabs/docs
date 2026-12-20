---
title: "Search and export diagram text"
description: "Use Jira filters to find Mermaid source, search for literal arrows and understand what Jira writes to CSV."
---

On **Release 2 for Jira Cloud**, these searches use **UML text**. A diagram stored only in **Mermaid UML** can appear in the panel without appearing in these results.

## Find work items with JQL

Run this Jira Query Language (JQL) query to find the sequence diagrams in the [example](../forge-successor/).

```text
"UML text.text" ~ "sequenceDiagram"
```

Existing Connect filters such as `"UML text" ~ "sequenceDiagram"` can miss words immediately after a line break in older values. Try the query above first. It searches the source property without updating any work item.

To keep the original filter, you can prepare search terms for a specific older value. **Update** writes to Jira and may add an issue history entry. Only do this on items you can edit.

1. Open **UML text** in the Jira list for the affected item.
2. Choose **Prepare Connect search terms** if offered. Check that the diagram text is unchanged.
3. Select **Update**, then rerun the original filter. If the action is unavailable, use the source property query instead.

## Find an arrow or a phrase

1. In Issue Navigator, start with a search broad enough to include the work items you need. Select specific items if you want to limit the search to those rows. A selection takes precedence over the current query or saved filter.
2. Open **Apps → Search UML text** and enter `->>`. The app searches the loaded source for that literal text, ignoring letter case.
3. Choose **Load more** when available. The match count covers only the work items loaded so far. Select a matching key to open it.

![Search UML text with the arrow entered and a single matching work item](../../../assets/mermaid-jira-r2-search.jpg)

*The arrow in the sequence diagram matches even though the flowchart above it uses a different arrow.*

## Read or export the source

In Jira List, widen the **UML text** column to see more of its single-line preview. Open **Details** for the line breaks.

Use Jira's CSV export with all fields, then look for the **UML text** column. Jira may write `&gt;` for `>`. For example, `->>` can become `-&gt;&gt;`. To reuse Mermaid code verbatim, copy it from the source editor. Check the source before reimporting any export.

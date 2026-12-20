---
title: "Security and data handling"
description: "What Mermaid for Jira Cloud Release 2 reads, where it draws diagrams and which data remains in Jira."
---

This page describes the Forge version of **Mermaid for Jira Cloud Release 2**. For the terms governing your use of Jira, consult your organization and Atlassian. See also the [Fulstech privacy policy](/privacy-policy/).

## Where data goes

The app renders Mermaid in your browser inside Jira using the bundled Mermaid library in strict mode. The Forge app has no external rendering service, external product analytics, Forge Remote or Fulstech-hosted database. It does not send diagram source to an external service to draw it.

| Data | Use and location |
| --- | --- |
| Diagram text and search terms | Jira stores the field values. Search terms help older Jira filters find words at the start of a line. |
| Work item identifiers, summaries, field configuration and edit permissions | Forge reads Jira data to display results, identify the right field and check whether you can edit it. |
| Selected keys, Jira query or filter and matching source | The app requests accessible results from Jira. Your browser filters the loaded source. |
| Field identifier and time | A temporary Jira issue property helps complete a clear of **Mermaid UML**. An interrupted operation can leave this marker in Jira. |

Source and summaries can include personal information. Avoid putting credentials or unnecessary sensitive data in diagrams. Keep Jira exports and copied source under the same access controls as the work item.

## Why Jira asks for permissions

- `read:jira-work` lets the app read fields, work items, metadata and search results with your permissions.
- `write:jira-work` lets you save **UML text** and lets the app maintain the clear marker on the work item.
- `write:app-data:jira` lets the app clear its own **Mermaid UML** field. The app checks your ability to edit the work item before using that operation.

The app checks license status for its features. Jira controls native field access, JQL and export.

## Retention and diagnostics

Jira manages the source and its history. Clearing a field changes its current value. It does not guarantee deletion from history, backups or downloaded copies. Before uninstalling, check what your organization needs to preserve. Do not rely on uninstalling the app to erase work item content.

Jira and Forge platform controls apply to residency and operational logs. This app offers no separate region selector. The app avoids logging diagram source. Support information you choose to send is handled separately. See [how to share a safe example](../support/#contact-support).

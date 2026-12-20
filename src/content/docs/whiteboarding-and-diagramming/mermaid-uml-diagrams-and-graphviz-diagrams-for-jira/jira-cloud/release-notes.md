---
title: "Mermaid for Jira Cloud Release 2"
description: "What changes when your Jira Cloud site moves from Connect to Forge."
---

This guide describes Release 2 on Forge. Check your installed version before following it. The [Connect guide](../usage/) still applies to sites using Connect.

## What stays the same

The upgrade uses the existing **UML text** field. Keep the `{uml}` markers around each diagram. Administrators can [compare a work item before and after upgrading](../administration/#upgrade-an-existing-connect-site).

## What changes

- [Edit multiple diagrams](../forge-successor/) in the work item and see changes after saving. Mermaid 13 can change the colors and spacing of existing diagrams.
- **Mermaid UML** is an optional separate field. Its contents appear in the same panel. Keep using **UML text** for the existing diagrams.
- Find a word or arrow in loaded results with **Apps → Search UML text**. [Check older filters](../search/) if a word at the start of a line is missing.
- Jira List shows one line. Widen the column for a longer preview. Jira CSV export can encode arrows. Use the editor when copying code.
- The Forge version uses [three Jira permissions](../security-and-data/#why-jira-asks-for-permissions). It renders diagrams in the browser.

Ask your administrator to check field permissions if you can see diagrams but cannot change them.

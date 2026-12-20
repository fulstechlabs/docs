---
title: "Mermaid for Jira Cloud"
description: "Draw workflows and conversations from text in a Jira work item. Choose the instructions for your version."
---

Show a review process or an exchange between systems alongside the Jira work that describes it. You write Mermaid as text in **UML text**. The **UML Diagrams** panel draws each diagram in the work item.

## Start with your version

| What you use | Where to start |
| --- | --- |
| Connect on Jira Cloud | [Set up the field and use the Connect panel](../usage/) |
| Release 2 on Forge | [Create your first diagram](../forge-successor/) |
| Jira Data Center or Server | [Open the separate deployment guide](../../jira-data-center-and-jira-server/overview/) |

If you're unsure which version is installed, ask your Jira administrator. The Forge guides apply only to sites that have Release 2 enabled. Keep your existing installation while planning an upgrade.

## Try a review workflow

On a work item you can edit, open **UML Diagrams**, choose **Edit** and save this example in an empty field. Keep any existing diagrams when editing a shared work item.

```text
{uml}
graph LR
  Draft --> Review --> Approved
{uml}
```

You should see three steps joined by arrows. You can also describe messages between participants with a sequence diagram.

![A review flow above a sequence diagram in the Forge panel](../../../assets/mermaid-jira-r2-panel.jpg)

*In this Forge example the first diagram shows the approval path. A second block draws the message below it.*

## Plan a rollout

- [Set up fields and check an upgrade](../administration/)
- [Find diagram text and export results](../search/)
- [Review permissions and data handling](../security-and-data/)
- [See what changes in Release 2](../release-notes/)

Use the [Atlassian Marketplace listing](https://marketplace.atlassian.com/apps/1223053/mermaid-for-jira-cloud-draw-uml-diagrams-easily) to check the version available to your site.

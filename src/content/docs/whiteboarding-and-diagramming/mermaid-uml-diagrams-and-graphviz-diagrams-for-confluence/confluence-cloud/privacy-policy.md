---
title: "Forge app privacy policy"
description: "What the three diagram macros store, which services receive diagram source, and how to request help with your data."
---

This policy covers the Forge version of **PlantUML, Mermaid UML, Graphviz for Confluence Cloud**, published by Fulstech. It applies when you open, edit or export a diagram, including a diagram first created with the Connect version.

## Diagram data in Confluence and Forge

Fulstech uses Atlassian-hosted Forge storage to save diagram source, configuration, previews and identifiers for your app installation. A Confluence page or its draft can also contain the original Connect macro source and references to the saved diagram. Opening an existing diagram can render its source before you make an edit.

Saved diagrams follow the data residency location of the host product for in-scope Forge storage. Mermaid editor snapshots are stored in the current browser. If you export a snapshot file or download diagram source or an image, you control the resulting file. [Atlassian Forge storage](https://developer.atlassian.com/platform/forge/storage-reference/)

## Who receives diagram data

| Feature you use | Destination and purpose |
| --- | --- |
| Graphviz | The app sends DOT source in an encoded HTTPS URL to Kroki at `kroki.io` to generate the image. Anyone who has the complete URL can recover the source. Kroki retains access logs containing the full request URL for less than 30 days. |
| PlantUML | The app sends source in an encoded HTTPS URL to `www.plantuml.com` to generate the image. PlantUML reports that it can temporarily record HTTP traces for troubleshooting and removes those logs afterward. The full URL can reveal the source. |
| Mermaid | The editor renders the diagram in your browser. If you choose to import a public GitHub Gist, your browser requests the selected Gist or revision from `api.github.com` and may retrieve its raw file from `gist.githubusercontent.com`. |

External services receive ordinary network request information. Requests to these services can be processed outside your Atlassian data residency region, including outside the European Economic Area. GitHub describes international processing, including in the United States. Consider the contents of a diagram before displaying it through a public renderer or sharing its render URL. [Kroki privacy policy](https://kroki.io/privacy.html), [PlantUML server FAQ](https://plantuml.com/faq), [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

## Retention and privacy requests

After uninstall, Atlassian retains Forge hosted data for 28 days. Reinstalling the app does not automatically restore that data. Confluence page history, browser snapshots, downloaded files and renderer logs each follow their own lifecycle. Your Confluence administrator can help with page content and versions. You can manage Mermaid snapshots in the editor and remove downloaded files on your device. [Forge storage recovery](https://developer.atlassian.com/platform/forge/storage-reference/#data-recovery-for-apps-with-hosted-storage)

For a privacy request, contact **support@fulstech.com**. Include your site, the macro type and the nature of the request. Fulstech uses the contact details and information you provide to handle it. A page identifier is usually sufficient to start. Keep confidential source and complete render URLs out of the initial message. [Fulstech support](https://fulstech.atlassian.net/servicedesk/customer/portals)

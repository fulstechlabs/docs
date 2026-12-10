---
title: "Usage (without browser extension)"
---

## Forge issue panel (Releases 2 and 3)

Open an issue and select **LaTeX** from the issue's apps to show the panel. The panel renders the app's **LaTeX text** field. Other text fields on the same issue keep their own values. You can use the panel without installing a browser extension.

1. Open **LaTeX** and select **Edit**. You need permission to edit the issue in its current workflow status.
2. Enter `{latex}x^2{latex}` and select **Save**. The panel displays x squared.
3. Reload the issue to see the equation again. Select **Edit** to reopen its source.

When your site upgrades from Connect, open the panel on an issue that already has a formula. The panel uses the existing field and its saved source.

### Write several equations in Release 3

Enclose each equation separately. Use `{latex-inline}x^2{latex-inline}` for inline math or `{latex-block}\frac{2}{5}{latex-block}` for a displayed fraction. The panel also recognizes the Connect form `{latex}…{latex}` and the delimiter pairs `//( … //)` and `//[ … //]`.

Each equation has its own LaTeX definitions. If a custom command appears in red, put its definition inside the same pair of delimiters as the command. For example:

```text
{latex}\newcommand{\sq}[1]{#1^2}\sq{x}{latex}
```

If the panel reports a missing brace, select **Edit**, fix the indicated formula and save. Other valid equations on the issue can still display.

### Edit the field in Jira

You can also enter the same source in **LaTeX text** on the Create screen, in issue details, or in Jira's newer transition editor. In bulk edit, select **LaTeX text**, enter the source, then check the selected issues and value in the preview before confirming.

The classic transition dialog shows the field as JSON. Keep the object Jira displays and change the value inside the quotes for `text`. For example, this saves x squared:

```json
{"text":"{latex}x^2{latex}"}
```

If the field is missing, ask your Jira admin to check the field context and screen for your project and issue type. On a team-managed project, add the app field to the project and the relevant work-type layout.

## Connect 1.x

These instructions and screenshots apply to sites running the Connect version. For rendering in Summary, Description and Comments, see the [browser extension guide](../usage-with-browser-extension/).

After installing and starting the trial period, the app will add a custom field name **LaTeX text** to the Jira instance.

The first step is to add the custom field **LaTeX text** to issue types and projects.

### For classic Jira projects

#### Associate the LaTeX custom field to issue screens

Navigate to the **Custom fields** page.

![LaTeX for Jira](../../../assets/external-7e926d1490e4a36b.png)

![LaTeX for Jira](../../../assets/external-bfd05a7f64382c75.png)

Search for the custom field **LaTeX text** and add it to screens.

![LaTeX for Jira](../../../assets/external-4578362930201747.png)

![LaTeX for Jira](../../../assets/external-5e987019a4893c3d.png)

![LaTeX for Jira](../../../assets/external-fbb4b8de05d114fb.png)

#### Add the **LaTeX** panel to the issue screen

On an issue view, click on the “three dots” icon and select **LaTeX**.

![LaTeX for Jira](../../../assets/external-5c4fd8126a9a7c6c.png)

### For Next-gen Jira projects

Click on **Project settings** on the left sidebar.

![LaTeX for Jira](../../../assets/external-99523016357c1eee.png)

On the **Project settings** page, click on **Apps** on the left sidebar.

![LaTeX for Jira](../../../assets/external-f475cc2761077474.png)

Click on **App fields** on the left sidebar and enable **LaTeX for Jira Cloud.**

![LaTeX for Jira](../../../assets/external-9edea863ac195939.png)

Go back to the **Project settings** page, click on **Issue types** on the left sidebar.

![LaTeX for Jira](../../../assets/external-a14893461410b900.png)

Drag the **LaTeX text** field from the right sidebar and drop it into the **Description fields** area.

![LaTeX for Jira](../../../assets/external-75edc2820fe16390.png)

![LaTeX for Jira](../../../assets/external-38167e93e6f3f532.png)

### Add LaTeX formulas to an issue

Click on the **Edit** button.

![LaTeX for Jira](../../../assets/external-a6a7931ffa877c47.png)

On Connect, use the panel’s **Edit** button to add or change formulas.

The LaTeX content is wrapped around by **{latex}…{latex}**.

Sample content:

```
{latex}
ax^2 + bx + c = 0
{latex}

{latex}
x = \frac{{ - b \pm \sqrt {b^2 - 4ac} }}{{2a}}
{latex}
```

![LaTeX for Jira](../../../assets/external-881ddc36d48fe2a6.png)

After that, click **Save**.

![LaTeX for Jira](../../../assets/external-9edb2d771155714f.png)

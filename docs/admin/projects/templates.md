---
title: Start from a template
description: Build a new Project, Topic, Challenge, or Flashcard from a ready-made template in the in-app Template Library.
audience: admin
section: projects
---

# Start from a template

## Overview

A **template** is a ready-made example - a whole **Project**, or a single **Topic**,
**Challenge**, or **Flashcard** - that you can copy and then customise. Starting from a
template gives you a working structure immediately, so you edit content instead of building it
from an empty page.

The **Template Library** is built into the platform. You reach it from the places where you
create things, browse or search the available templates, preview one, and use it. This guide
covers that in-app library. (You can also download a template as a file and import it - see
[Start a project from a template file](../import-export/project-templates.md).)

> **Availability:** the in-app Template Library is a platform setting. On **Gametize.com** it
> is on by default. On self-hosted **Enterprise platforms** it is usually off - when it is off,
> the creation screens offer a **Download a template** option instead of a **Select a template**
> gallery (see [Start a project from a template file](../import-export/project-templates.md)),
> and there is no in-app topic-template gallery. If you want the gallery enabled on your
> platform, contact your platform administrator.

## Who can use this

Browsing the library needs an administrator sign-in on your platform. Creating a project from a
template follows the same rule as creating any project on your platform - on some Enterprise
platforms project creation is limited to Super Admins; on **Gametize.com** any account
administrator can create projects. Topic, Challenge, and Flashcard templates are available to
the roles that can add that content to a Project (owners and administrators).

## Find the library

Templates are offered where you create, not from a single main menu item:

| Where | What you see (when the gallery is on) |
| --- | --- |
| **New Project** hub | **Start from a template** - "Choose a ready-made project and customize it." -> **Select a template**. |
| **New Topic** screen | A **Start from a template** option, or a **Select from a Topic Template** tab. |
| **New Content** (Challenge) screen | A **Select from a Challenge Template** tab beside **Select a Challenge Type**. |
| **New Flashcard** screen | A **Select from a Flashcard Template** tab. |

> **[Screenshot placeholder]** - the New Project hub showing the **Start from a template** card.

## Browse and search Project templates

**Select a template** opens **Select a Project Template**:

- The main area lists template cards grouped by category. Each card shows the template's image,
  title, and a short description.
- Use the sidebar to narrow the list: type in **Filter by keywords** (clear it with **Clear**),
  pick **All templates**, or choose a category.
- If nothing matches, you see "There are no Projects matching your search keyword/phrase."

The number and range of templates depends on what your platform has published; Gametize.com
carries a working library, while some Enterprise platforms ship the library empty until their
administrator adds templates.

## Preview a template

On a template card, select the **preview** icon to open **Preview Template** - a live
player-facing view of the template so you can see how it reads before using it. For a fuller
look, open the template's detail page: it shows the template's title, tags, an **About this
Template** description, a full preview, and a **Use Template** button.

## Use a Project template

1. On the template card, select **Use this Template** (or **Use Template** on its detail page).
2. The platform creates a new **Project** from the template and opens it. You are added to it
   as a player so you can see it from the inside.

> **Gametize.com:** the new Project opens on its Topic list and starts **private** and
> unpublished - switch it to public in [Project settings](./project-settings.md) when you are
> ready. On Enterprise platforms, the new Project opens in the project editor.

Everything in the copied Project - Topics, Challenges, Rewards, settings - is editable, exactly
like a Project you built yourself. Review the titles, images, dates, and any example branding
before you publish.

### Use a template to fill an existing empty Project

You can also apply a template to a Project you have already started but not filled in. When you
open the library from a specific Project, the heading shows you are choosing a template for it
and offers **<< Back to Project Creation Options**; **Use this Template** then imports the
template's content into that existing Project instead of creating a new one.

## Topic, Challenge, and Flashcard templates

The same pattern works one level down:

- **Topic template** - on the New Topic screen, choose the **Select from a Topic Template** tab,
  browse or search, **Preview** a card, then **Use Template**. The Topic is added to your current
  Project and opens in the Topic editor.
- **Challenge template** - on the New Content screen, choose **Select from a Challenge Template**,
  then **Preview** and **Use Template**. The Challenge is added to the current Topic and opens in
  its editor. Some Challenge types are not offered for certain Topic types; where they are
  excluded you see "These templates are not available for this Topic type."
- **Flashcard template** - on the New Flashcard screen, choose **Select from a Flashcard
  Template** and use one the same way.

## Things to know

- **A template is a copy, not a link.** After you use one, your Project or content is
  independent - the original template changing later does not change what you already created.
- **You are added as a player** of a Project you create from a template, so you can preview it
  as players see it. Remove or keep yourself as you prefer in the Player Manager.
- **Templates never contain players or player activity** - only structure and settings.
- **When the in-app gallery is off**, the New Project screen offers **Download a template**
  instead, which opens the public Template Library to download a file you then import. There is
  no file-download route for Topic templates - those only work through the in-app gallery.

## Troubleshooting

| Problem | Cause and fix |
| --- | --- |
| No **Select a template** option, only **Download a template** | The in-app Template Library is not enabled on your platform. Use the file route, or ask your platform administrator to enable the gallery. |
| A template card's preview is blank or slow | The preview loads a live player view; it needs a moment. Check your connection or open the detail page's full preview. |
| "These templates are not available for this Topic type." | Challenge templates are filtered by Topic type. Pick a Topic type that supports those templates, or add the content another way. |
| No templates listed at all | Your platform's library may be empty (common on Enterprise until an administrator adds templates). |

## Related documentation

- [Create a project](./create-a-project.md) - the full creation flow, including templates from
  the hub.
- [Start a project from a template file](../import-export/project-templates.md) - the download-
  and-import route.
- [Project Tools overview](./project-tools.md) - where the New Topic and New Content entries sit.
- [Project settings](./project-settings.md) - review and publish your new Project.

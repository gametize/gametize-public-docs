---
title: Create a project
description: Create a new project from the dashboard, with a template, an import file, or from scratch.
audience: admin
section: projects
---

# Create a project

## Overview

A **Project** is the space your players join: it holds your **Topics**, **Challenges**,
**Flashcards**, **Rewards**, **Teams**, and **Players**. Creating one takes a minute - you
name the project and set a few basics, then add content afterwards.

From the **Dashboard**, select **New Project** to open the project creation hub, titled
**How would you like to create a project?** (If AI content creation is available on your
platform, the hub leads with an AI option instead: describe your audience and goals and the
assistant drafts the project structure for you. See
[Create a project with AI](./create-a-project-with-ai.md).)

## Who can create projects

- **Gametize.com:** every account administrator can create projects; the **New Project**
  button is always available on your dashboard.
- **Self-hosted platforms:** project creation can be restricted to Super Admins. If the
  button is greyed out, a note explains that only Super Admins can create new projects -
  ask your Super Admin to create one for you, or to grant you the ability.

## Create a project from scratch

1. On the **Dashboard**, select **New Project**.
2. On the creation hub, choose **Build from scratch** -> **Start from scratch**.
3. Complete the **New Project** form:
   - **Image (Optional)** - the project's icon, shown to players. Select the image placeholder
     to upload a picture.
   - **Title** - required, between 1 and 100 characters.
   - **Description (Optional)** - up to 10,000 characters. Where AI description generation is
     enabled, **Generate Description with AI** drafts one from your title.
   - **General Settings**
     - **Project Code (Optional)** - a short code (up to 15 letters and numbers, at least one
       letter required) that lets players find the project by code in the mobile apps. If the
       project also runs on the web, the code forms the web address
       `your-web-domain/project/CODE`. As you type, the field confirms whether the code is
       available: **Looking good!** or **Already in use!**. You can leave it empty and add a
       code later in Project Settings.
     - **Support Email** - an address that may be shown to your players when a Support button
       is added to the project in the Project Customizer. Support teams may also contact you
       here.
     - **Privacy** - choose **Public Project** (anyone can participate) or **Private Project**
       (only invited players may participate). This selection is not recommended to change
       after launch. See [Project privacy](./publish-and-privacy.md).
4. Select **Save Details**.

You are taken to the new project's **Topic Manager**, ready to add your first topic. The
project starts unpublished - players cannot see it until you publish it.

> **Gametize.com:** the creation form does not ask for a privacy choice. New projects are
> created **private**, so they do not appear in public listings or start consuming public
> usage until you are ready. Switch a project to public any time in
> [Project Settings](./project-settings.md).

> **[Screenshot placeholder]** - the New Project form with General Settings expanded.

## Other creation methods

The hub offers three alternatives to building from scratch:

| Option | When to use it |
| --- | --- |
| **Start from a template** / **Browse templates** | Pick a ready-made project and customise it. Where the in-app template gallery is available, select **Select a template**; otherwise **Download a template** opens the public template library, and you then import the downloaded file. See [Start from a template](./templates.md) and [Start a project from a template file](../import-export/project-templates.md). |
| **Import a file** -> **Select an import file** | Recreate a project from an exported `.gametize` project file. See [Import and export project files](../import-export/project-files.md). |

Imported projects follow the same post-import rules as the platform's create flow, covered in
the import guide.

## Things to know

- **Publishing is separate from creating.** A new project is not visible to players until you
  publish it. See [Publish and unpublish a project](./publish-and-privacy.md).
- **The project code must be unique** across the platform. Keep it short and memorable -
  players type it to join by code.
- **Support Email is player-facing** once a Support button is enabled, so choose an address
  someone monitors.
- After creation, everything on the form remains editable in
  [Project Settings](./project-settings.md).

## Troubleshooting

**The New Project button is greyed out.**
On restricted platforms, project creation is limited to Super Admins. Ask a Super Admin to
create the project, or to add you as an owner of an existing one.

**My project code shows "Already in use!".**
Another project already has that code. Try a variation; codes are shared platform-wide.

## Related documentation

- [Project settings](./project-settings.md) - change the title, image, code, and advanced options.
- [Create a project with AI](./create-a-project-with-ai.md) - let Gametize AI draft the structure
  (where enabled).
- [Publish and unpublish a project](./publish-and-privacy.md) - make the project live and set privacy.
- [Reset or delete a project](./reset-and-delete.md) - the other project lifecycle actions.
- [Import and export project files](../import-export/project-files.md) - move projects between platforms.
- [Organise projects on your dashboard](../dashboard/organise-projects.md) - pin and group your projects.

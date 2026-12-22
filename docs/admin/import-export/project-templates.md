---
title: Start a project from a template file
description: Download a ready-made project template and import it as a new project.
audience: admin
section: import-export
---

# Start a project from a template file

## Overview

A **template** is a complete, ready-made project - topics, content, rewards, and settings -
published in Gametize's public **Template Library** at
[gametize.com/templates](https://gametize.com/templates). Each template page lets you
download the template as a project file, which you then import to create your own copy.

This is the quickest way to launch a new project without building it from scratch: the
imported copy behaves like any project you create yourself, and every part of it is editable.

## Who can use this

Anyone can download a template file - no sign-in is needed on the Template Library. To import
it, you need an account on a Gametize-powered platform (including Gametize.com) with project
creation rights.

> **Gametize.com:** importing is available on all plans.

## Download a template file

1. Open the [Template Library](https://gametize.com/templates) and choose a template.
2. On the template's page, select **Export Template**.
3. A project file (`.gametize`) downloads to your computer. It holds the template's full
   content structure - no players or player activity are ever part of it.

## Import the template as a new project

1. On your **Dashboard**, select **New Project**.
2. Choose the import option (**Import a file** -> **Select an import file**). Where your
   platform shows an in-app template gallery, you can pick a template there instead - it
   creates the new project for you directly, with no file to download. See
   [Start from a template](../projects/templates.md).
3. Upload the `.gametize` file you downloaded.
4. The platform creates a new project from the template and opens its topic list.

Imported projects start **unpublished**, so nothing is visible to players until you are ready.

> **Gametize.com:** a project created from an imported file starts **private** (invite-only) -
> switch it to public in [Project Settings](../projects/project-settings.md) if you want open
> joining.

Before you import, check what a template file does and does not carry over - for example,
reward voucher codes and player assignments are not included:
see [Importing and Exporting Project Files](./project-files.md).

## Things to know

- **A file is a snapshot.** Downloading a template again later gives you the updated version;
  a project you already created from a template does not change.
- **Templates are starting points.** Review titles, images, dates, and support details after
  importing - and replace anything branded to the template's original example.
- **File limits apply.** Import rejects files larger than 5 MB, and files not produced by a
  Gametize export.
- **Plan gating (Gametize.com).** Exporting *your own* projects is plan-dependent; downloading
  and importing public templates is not.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| The import rejects the file | Check that it is the `.gametize` (or `.json`) file from the template page, under 5 MB, not renamed. |
| **New Project** is restricted on your platform | On some self-hosted platforms only Super Admins can create projects - ask yours to import the template, or to grant you the ability. |

## Related documentation

- [Create a project](../projects/create-a-project.md) - all the ways to start a project.
- [Start from a template](../projects/templates.md) - the in-app Template Library, when your
  platform has it.
- [Importing and Exporting Project Files](./project-files.md) - the file format, what it
  contains, and post-import checks.
- [Publish and unpublish a project](../projects/publish-and-privacy.md) - make your new
  project visible to players.

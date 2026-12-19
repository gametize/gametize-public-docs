---
title: Project settings
description: Update your project's title, image, description, code, support email, privacy, and advanced behaviour.
audience: admin
section: projects
---

# Project settings

## Overview

**Project Settings** is the single page where you configure the project itself: how it is
identified to players (**title**, **image**, **description**, **Project Code**), who can join it
(**privacy**), and how parts of the player experience behave (**Teams**, **Communities**,
comment limits, and more). Changes here never touch your Topics or Challenges - those are
managed in their own managers.

## Who can use this

Only the project **owner** and **Project Administrators** see the **Project Settings** entry
and can save changes. Moderators and User Managers see the project screens but not this page.

## What you need first

A project. If you have not created one yet, see [Create a project](./create-a-project.md).

## Open Project Settings

From any project screen, open the **Project Tools** sidebar and select **Project Settings**.
The page header shows the page title **Project Settings**, the **Project Link** (the player
web address, on platforms with a web application), and the project's **ID**. Two sticky
buttons stay at the top-right: **Save** and **Publish** or **Unpublish** (see
[Publish and unpublish a project](./publish-and-privacy.md)).

## Edit the basics

| Field | Required? | Effect |
| --- | --- | --- |
| **Image (Optional)** | No | The project's icon, shown to players across the apps. Select the image area to upload or change it. |
| **Title** | Yes | The project's name, 1-100 characters. Shown to players. |
| **Description (Optional)** | No | Up to 10,000 characters. Where AI is enabled, **Generate Description with AI** drafts one from your title. |
| **Heading (Optional)** | No | A formatted heading shown on the player content list, activity, and leaderboard pages (up to 3,000 characters). Only on this page - it is not offered at creation. |

## General Settings

- **Project Code (Optional)** - up to 15 letters and numbers, with at least one letter, and
  unique across the platform. Players use it to find the project by code on the mobile apps;
  on the web it forms part of the player address `your-web-domain/project/CODE`. The field
  validates live: **Looking good!** when available, **Already in use!** when taken.
- **Support Email** - "This email may be shown to your players." It powers the Support button
  you can add in the **Project Customizer**, and the vendor support team may contact you at
  it. Leave it blank to hide the Support button.
- **Privacy** - switch between **Public Project** (anyone can participate) and **Private
  Project** (only invited players may participate), and manage guest sign-in. The form notes
  that you are **not recommended** to change privacy after launch. Full details:
  [Project privacy and publishing](./publish-and-privacy.md).

> **Gametize.com:** the settings form also asks **What is your Project for?** - a required
> **Use Case** choice (for example Employee Onboarding, Learning & Development, Customer
> Loyalty Programs, Others). Pick the closest option; it does not change any behaviour, it
> helps the support team understand your setup.

## Advanced Settings

Scroll below General Settings to the **Advanced Settings** block. Toggles save with the
**Save** button like everything else on the page.

### Visibility Settings (Optional)

**Hide Completed Topics** (Beta) - when **Enabled**, players no longer see completed Topics in
the content list. This may not be supported on all web and mobile platforms yet; contact
support for your configuration.

### Content Settings (Optional)

**Character limit for Posts and comments** - the maximum characters players may enter for
Posts, comments, and replies in this project. Leave it empty to use the default limit.

### Community Settings (Optional)

**Enable Communities** - when **Enabled**, players can access the community Boards to create
Posts and Comments. Manage boards and moderation from the **Community Manager**.

### Team Settings (Optional)

**Enable Teams** - when **Enabled**, Team leaderboards, players' Team memberships, and Team
profile pages become visible in your project. With Teams enabled you can also set:

- **Allow Players to create and edit Teams** - otherwise only admins create or update Teams
  from the admin console.
- **Allow Players to join and invite others to Teams** - otherwise only admins assign players
  to Teams.
- **Allow Players to leave Teams** - requires joining to be allowed. Otherwise only admins
  remove players from Teams.
- **Minimum Team size** - players needed before a Team becomes active (blank = no minimum).
- **Maximum Team size** - the most players allowed in a Team (blank = unlimited).

> **Gametize.com:** enabling Teams can restore Team-related menu buttons; if you have custom
> menu buttons you may need to re-enable the Team button in the **Project Customizer**.

Below the team options, a note points out that invite and referral rewards (including the
points they award) are set up as **Awardable Actions**, not on this page.

## Save your changes

Select **Save** (top-right) or **Save Details** (page foot). A confirmation appears - "Your
updates are saved." - and you stay on the page. If you navigate away with unsaved edits, the
console warns you first.

## Things to know

- Changing the **Project Code** changes the player web address and the code players type in
  the apps - announce it to existing players.
- **Privacy** changes affect who can join immediately; read
  [Project privacy and publishing](./publish-and-privacy.md) before switching a live project.
- The settings page is for the project as a whole. Content lives in the
  **Topic Manager**, rewards in the **Reward Manager**, and look-and-feel in the
  **Project Customizer**.

## Troubleshooting

**I don't see Project Settings.**
Your role must be owner or Project Administrator. Ask the project owner to check your access
in the **Administrator Manager**.

**My Project Code is rejected.**
Codes are limited to 15 letters/numbers (at least one letter) and must be unused - "Already in
use!" means another project holds it.

## Related documentation

- [Create a project](./create-a-project.md)
- [Publish and unpublish a project](./publish-and-privacy.md)
- [Project Tools overview](./project-tools.md)
- [Organise projects on your dashboard](../dashboard/organise-projects.md)

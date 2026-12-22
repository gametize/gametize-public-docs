---
title: Your Project Home Screen
description: The admin console's project landing page - header controls, inbox, announcements, topic list - and how to share the project with players.
audience: admin
section: projects
---

# Your Project Home Screen

## Overview

Every Project you manage has a **home screen** in the admin console - the page you reach
by pressing **Manage Project** on a dashboard card, choosing the Project in the
**Your Projects** sidebar, or opening it from the breadcrumb. It is the control room for
one Project: the header identifies the Project and holds its quickest switches, and the
body lists its **Topics** so you can jump into content.

This guide covers the home screen's chrome and entry points - the header, inbox,
announcements, and the Topic list area - plus how you **share** a published Project with
players. Managing Topics and content itself is covered in the content guides, reached
from the links below.

## Who Can Open It

Every project role lands here: **Owner**, **Project Administrator**, **Moderator**, and
**User Manager**. What you see is filtered by your role - the gear, **New Topic**, and
bulk controls are for owners and administrators; the body of the list follows your access.

## What the Header Shows

Across the top of the page:

| Item | What it does |
| --- | --- |
| **Project image** | The Project's display image. Select it to open **Project Settings**, where you change it. |
| **ID** | The Project's reference number - quote it when contacting support. |
| **Title** | The Project name. |
| **Gear (Settings)** | Opens **Project Settings**. Visible to owners and administrators. |
| **Inbox button** | Opens your admin **Inbox** - messages from players (such as reward redemptions to process). Hidden for the User Manager role. |
| **Share button** | Opens the share popup - see [Sharing the Project with Players](#sharing-the-project-with-players). Only appears once the Project is **published**. |
| **Packages** | Any **Packages** the Project belongs to appear as chips under the title. |
| **Project Link** | The player-facing web address of the Project. Published Projects show it; unpublished ones note that the link will be available once published. |

If the Project is **not published**, a red status bar sits across the top of every
project screen, including this one, with a **Publish** call to action - see
[Publish and privacy](./publish-and-privacy.md).

**Gametize.com:** the header also carries the Project's **plan** information (current
plan, renewal, and an **Upgrade Plan** entry for owners), and shows the **Project Code** -
the short code players enter in the Gametize mobile app (iOS and Android) to jump
straight into your Project. If none is set yet, the row offers **Create a code**, which
takes you to Project Settings. On Enterprise platforms, a platform super admin also sees
an **edit** link beside the Packages row.

## Announcements

Below the header, the Project's **announcement** block shows any Project-level
announcement - a short notice you create there that is shown to players in the Project.
Owners and administrators can create, edit, or remove it from this block. Players receive the
note once the Project is published and they can access it. See
[Announcements](./announcements.md).

## The Topic List

The body of the page is the Project's **Topic List**:

> Topics are groups of content (i.e. challenges or flashcards) in your Project.

- **New Topic** - opens the topic creation hub (owners and administrators).
- **Current / Archived** tabs - switch between active Topics and the ones you have
  archived (owners and administrators).
- **Manage Topic Categories** - create and arrange the categories that group Topics
  (owners and administrators).
- **Bulk Actions: Reorder Topics** - drag Topics into the order players see them. The
  control appears once the Project has more than one Topic.
- **Search box** - filter the Topic list by keyword.

Selecting a Topic takes you to its content list. Creating, editing, and ordering Topics
and Challenges are covered in [Manage Topics](../content/manage-topics.md) and
[Create and manage Content](../content/manage-content.md).

## Sharing the Project with Players

Players reach a Project in one of three ways: the **web link**, the **Project Code** in
the mobile app, or a **QR code**. All of them are collected in one popup.

> **Who can share:** every project role that can open the project home can use the
> **Share** button there. The button appears only once the Project is **published**.

### Open the share popup

1. Open the Project's home screen.
2. Select the **Share** button in the header.

**Share your Project** opens with three areas.

### Share your Project

The **Project Share Link** is a ready-to-post link to the Project, shown in a copyable
field with its own **QR code**. Icon buttons let you post the link to social platforms.
Use this link in emails, posts, and printed material.

### Access your Project

- **Web link + QR** - the Project's Player web address with a scannable QR code beside
  it. Players scan the code, or open the link, to reach the Project in a browser.
- **Project code** - the short code (up to 15 characters) that identifies the Project in
  the mobile apps. If it is not set yet, select **Set a Project code**, which takes you
  to Project Settings.
- **Embed your Project** - an iframe snippet you can paste into your own website so the
  Project plays inside the page. It mirrors the embed code on the
  [embed and API page](./embed-and-api.md).

If the Project is still unpublished, a warning sits on top of this section:

> Please publish your Project before you share it.
> These links will not work yet as your Project is still unpublished.

If the platform has no player web app configured, this section says so instead
("A default web application is not configured.") - the share link and QR options still
work for mobile apps.

### Live Feeds

Two public pages update themselves as players engage with the Project - useful on a
screen in your venue or on your site:

- **Project Activity** - a running feed of what players are doing in the Project.
- **Project Leaderboard** - the Project's rankings, live.

Each row gives you a copyable link and a QR code.

### What players see when they join

What happens after a player opens the Project - joining, sign-up, or guest access -
depends on the Project's **privacy** setting and sign-in configuration. See
[Publish and privacy](./publish-and-privacy.md) and the player getting-started guides.

## Things to Know

- **The Share button needs a published Project.** Unpublishing hides the Project from
  players everywhere - previously shared links stop working until you publish again.
- **A Private Project still has links and codes.** Privacy controls *who can join*, not
  whether the link exists - invited players use the same web link or Project code.
- **Editing this screen changes nothing for players by itself** - publishing, content,
  and settings each take effect where they are made.
- The **Inbox** is per-administrator: it shows messages for the Projects you manage.

## Related documentation

- [Project cards on your dashboard](../dashboard/project-cards.md) - the view one level
  out, including card shortcuts into this screen.
- [Project Tools overview](./project-tools.md) - every manager and setting for the
  Project, from the sidebar under this header.
- [Publish and privacy](./publish-and-privacy.md) - publish, and decide who can join.
- [Project settings](./project-settings.md) - image, name, Project Code, and support
  email.
- [Embed code and API access](./embed-and-api.md) - the dedicated embed page.

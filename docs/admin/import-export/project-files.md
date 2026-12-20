---
title: Importing and Exporting Project Files
description: Download a project or topic as a portable file and recreate it elsewhere.
audience: admin
section: import-export
---

# Importing and Exporting Project Files

## Overview

Your platform includes a **content file** feature that lets you download a Project (or a single
Topic) as a portable file, and upload such a file later to recreate that content - in the same
account, a different Project, or even a separate account.

A content file captures the **structure and settings** of your content: Topics, Content
(Challenges and Flashcards), Rewards, Achievements, Maps, and the design settings that hold them
together. It never captures people: no Players, Teams, progress, or activity history travel in a
file.

This guide lists exactly which data points come with a file, which never do, and how the platform
applies them on import.

## The File at a Glance

| | |
| --- | --- |
| **Formats** | `.gametize` (what Export produces) or `.json`. No other formats are accepted. |
| **Maximum file size** | 5 MB per upload. |
| **File name when exported** | A Project file is named like `Project 123 - 2026-10-07 at 10.53.32 AM.gametize`; a Topic file starts with `Topic ...` the same way. |
| **Two kinds of file** | **Project file** - everything in a Project (see tables below). **Topic file** - a single Topic with its Content. |
| **Images** | Images (banners, backgrounds, Content images, Reward/Achievement/Map images, Topic/Challenge/Reward Category images, option images) are included, and on import they are copied into your own account rather than referencing the original. |

## Who Can Import and Export

| Role | Import a file | Export a Project or Topic |
| --- | --- | --- |
| **Project Owner** | Yes | Yes |
| **Project Administrator** | Yes | Yes |
| **Moderator** | No | No |
| **User Manager** | No | No |

> **Gametize.com:** exporting is a **paid feature** - it depends on your subscription plan. If
> your plan does not include it, the **Export Project** and **Export Topic** tools show a
> **Locked** tag and take you to the plan-upgrade screen instead. Importing is available on all
> plans.

## Where to Find the Tools

**Export a Project** - open the Project, click **Tools**, scroll to the **Export** section, and
click **Export Project**. On the export screen, click **Download Export File**.

**Export a Topic** - open the Topic, click **Tools**, scroll to **Export**, and click
**Export Topic**, then **Download Export File**.

**Import into a new Project** - from the Project creation options, select **Select an import
file**, then upload your file. The platform creates the Project for you.

**Import into an existing Project** - open the Project, click **Tools**, and click
**Import Project**. The import screen explains: *"This import will add new Topics. However,
current Topics, their Content, and player activities will not be affected."*

After a successful import you land on the Project's Topic list.

## What a Project File Contains

### Project Settings

| Data point | Notes |
| --- | --- |
| Project title and description | |
| Project banner image and background images | Copied into your account on import. |
| Private setting (invite-only Project) | |
| Community (Discussion) enabled | Switches the Community on/off only - see the Community guides for its content. |
| Challenge search enabled | |
| Guest access enabled | Applies only if your platform allows guest access. |

### Community Appearance

The Community page identity saved under **Tools -> Community Settings** travels with the file:
Community Title, Description, Banner image, and Background image.
(See [Community Settings](../community/community-settings.md).)

### Reward Store Settings

| Data point | Notes |
| --- | --- |
| Points validity window (from / until) | |
| Store redemption limit | |

### Email Templates

Any custom email templates for the Project come along - each template's type, subject, and body.

### Topics

Every Topic in the Project is included, in your Topic display order:

| Data point | Notes |
| --- | --- |
| Topic title and description | |
| Topic banner and background images | |
| Topic type | Standard, Personality Quiz, or Challenge Pool. |
| Private setting (invite-only Topic) | |
| Published state | Controls auto-publish on import - see *After the Import*. |
| Allow Players to reset Topic progress | |
| Completion feedback popup | |
| Hide completed Content from the Topic list | |
| Maximum number of Content per Topic | |
| Topic bonus points | |
| Unlocking rules | e.g. "unlocks after Topic A is completed". Re-linked to the new copies on import. |

For **Personality Quiz** Topics, the result tags are included too: tag name, description, image,
extra fields, display order, and published state.

### Content (Challenges and Flashcards)

All Content inside each Topic is included. The common data points are:

| Area | Data points |
| --- | --- |
| Basics | Title, description, main image and image display style, Content type. Flashcard navigation (the next-step destination) travels too, and is re-linked to the new copies on import. |
| Completion | Repeat frequency (default once per player; otherwise Anytime, Every hour, Every 12 hours, Every 24 hours, Every week, Every month), repeat until correct, minimum view duration, photo-only, location-only, completion count limit, admin-approval-to-complete, private completion. |
| Answers (Quiz-type Content) | Quiz style (e.g. single-select, multi-select, hangman, reorder, spin the wheel, scratch card, memory, watch a video), random option order, correct answer key, per-option text/image/value/points/feedback, option feedback messages. |
| Feedback | Correct and incorrect completion messages. |
| Points | Points and second points with limits, vote points with limit, bonus points and per-member requirement, team bonus points and team size requirement, how team points are shared among members. |
| Answers (Form Content) | Each field: label, input type (text, integer, decimal, date, duration, option list, rating scale), required setting, per-field points; option lists and scale levels (label, value, min/max labels) come with the field. Date fields keep their allowed range. |
| Answers (Video) | Video length limit and character limit. |
| Availability | Calendar windows: start/end times with repeat pattern. |
| Locking | Unlocking rules (e.g. "unlocks after Challenge B"), re-linked on import. |
| Categories | Which Content (Challenge) Categories of the Topic the item is assigned to. |

**Content types that come through a file:**

| Included | Not imported |
| --- | --- |
| Normal, Quiz, Prediction, Flashcard, Video, QR, Code, Key, Quiz Repeat, Survey, Invitation, Form (multi-field), Personality Quiz, Website-embed (External) | **Scale Challenges** and **API Challenges** - their basic text comes in the file but they are skipped on import. Recreate these two types manually after importing. |

### Rewards

Every Reward in the store is included:

| Data point | Notes |
| --- | --- |
| Name, and the three descriptions (before / after redemption / after collecting) | |
| Reward image | |
| Reward type | Standard, Code, or Option. |
| Price, quantity, ownership limit, redemption interval | |
| Admin-awarded only, collection on/off, allow cancelling collection | |
| Reward visibility (Public / Private) | A Private Reward stays Private in the imported Project. Files created before this setting existed import every Reward as Public. |
| Option list | For Option-type Rewards - option name and quantity. |
| Unlocking rules | Re-linked to the new copies on import. |
| Categories | Which Reward Categories of the Project the Reward is assigned to. |

> **Note:** for **Code** Rewards, the Reward itself and its settings come along, but the actual
> voucher code list does not - codes are managed separately from this tool, so re-upload them
> after importing.

### Achievements

Each Achievement comes with its name, descriptions, image, and unlocking rules (condition and
thresholds). Earned-player statistics and certificate attachments do not travel in files.

### Topic Categories

The Project's Topic Categories (the categories you assign Topics to) come along with their name,
description, and image - together with which Topics were assigned to each category. On import the
categories are recreated, the Topics are linked back to them, and Map category-links still resolve.
If a category with the same name already exists in the destination Project, the existing one is
reused instead of a duplicate being created. Category display order and publish state are not
carried - new categories are added at the end of the list and start published, like creating them
in the admin console.

### Challenge Categories

Each Topic also carries its own Content (Challenge) Categories - the categories you assign
Content to inside that Topic - with name, description, and image, and which Content is assigned to
each. These travel in both Project files and Topic files. On import, the categories are recreated
for the new Topic first, then each imported Content item is linked to its recreated categories.
Content Categories are per Topic, so a Topic's categories never clash with another Topic's. If a
category with the same name already exists on the destination Topic, the existing one is reused
instead of a duplicate being created. Category display order and publish state are not carried.

### Reward Categories

The Project's Reward Categories (the categories you assign Rewards to in the store) come along
with their name, description, and image - and which Rewards are assigned to each. On import, the
categories are recreated before the Rewards, then each imported Reward is linked to its recreated
categories. Unlike Topic and Content categories, Reward Categories have no name check, so
re-importing the same file into one Project creates a fresh copy of each category rather than
reusing an existing one. If this matters to you, tidy up any duplicate categories after importing.

### Maps

Project Maps are included with their title, description, image, type, and size - together with
every hotspot (type, label, on-map position and size, and the Topic, Topic Category, Content,
or Content Category it links to) and any map variants. Map topic-links and category-links are
re-pointed to the new copies on import.

Topic Maps (created from a Topic's own **Tools -> Map Manager**) travel inside their Topic in
both Project files and Topic files, with the same fields and variants. On import they are
recreated under the new Topic, and their hotspots are re-pointed to the Topic's new Content
and Content Categories. Hotspot links that cannot be re-pointed (for example, the linked
Content was skipped during import) are dropped for that hotspot - the map itself still
imports. Topic Maps start unpublished on import, like Project Maps.

## What Files Never Contain

| Never in a file | Why |
| --- | --- |
| Players, Teams, and all accounts | Files carry content structure only. |
| Player progress, completions, points balances, leaderboards, activity history | Nothing about player activity is exported. |
| Alerts / announcements (content and delivery history) | A new Project must never re-send someone else's announcements. |
| Scheduled publish and expiry dates (Topics and Content) | Schedules belong to the destination campaign - set them again after importing. Calendar availability windows are separate and *are* included. |
| Home-screen carousels and widget slides | Managed outside this tool. |
| Action point settings, team settings | Platform/gameplay settings you configure per Project. |
| Voucher code lists for Code Rewards | Upload codes again after import. |
| Player assignments for Private Rewards (who may see/redeem one) | Only the Public/Private setting travels. An imported Private Reward has no assigned players - re-assign them on the Rewards Manager. |
| Display order for Rewards, Achievements, and Maps | New items are added at the end of their lists; reorder as needed. (Imported Topics keep their order relative to each other.) |

## Topic Files (Single-Topic Import/Export)

**Export a Topic** produces the same kind of file, limited to that one Topic: its settings, its
Content (with options, fields, unlock rules, calendar windows, and Content category assignments),
its Content (Challenge) Categories, and its Personality Quiz tags where relevant. The Topic's own
unlocking rules and Topic category assignments are *not* included in a Topic file.

A Topic file can only be **imported into an existing Project** - from that Project's
**Tools -> Import Project**. It adds the Topic as a new Topic alongside your current ones.

## Importing: New Project vs Existing Project

| | Import as **new Project** | Import into an **existing Project** |
| --- | --- | --- |
| Topics, Content, Rewards, Achievements, Maps | Created from the file | **Added** to the Project - existing Topics and Content are untouched |
| Topic Categories | Created from the file (Topics are linked back to them) | **Added** - but a category whose name already exists is reused instead of duplicated (so Topic links and Map category-links still resolve) |
| Challenge Categories | Created with each Topic (Content is linked back to them) | **Added** with each imported Topic - each new Topic carries its own Content categories |
| Reward Categories | Created from the file (Rewards are linked back to them) | **Added** - a fresh copy of each category is created even if the same-named category already exists (Reward Categories have no name check), so remove duplicates if needed |
| Project name, description, images | Set from the file | **Not changed** - your existing Project keeps its settings |
| Community appearance, store settings, email templates | Set from the file | Not changed |
| Privacy, Community/guest/search switches | Set from the file | Not changed |

So you can safely top up a running Project with new Topics from a file without disturbing what
Players are already working on.

## After the Import - What to Check

1. **Publish states.** Content keeps its published/unpublished state from the file. A Topic is
   auto-published only if it was published **and** at least one of its Content items is
   published. Imported **Rewards and Maps start unpublished** - publish them when ready. Imported
   **Achievements start published**, exactly as when you create one in the admin console.
2. **Gametize.com: new-Project imports start private.** Importing as a new Project keeps it
   private (invite-only) until you publish it and choose its visibility - an exception is made
   only for files created with the platform's AI tools, which arrive public and published.
3. **Images.** Imported images are stored in your own account, so future changes to the original
   Project do not affect them.
4. **Skipped items.** If individual items can't be imported (for example a Reward image is
   missing, or a Scale/API Challenge), they are skipped and the rest of the import continues.
   Check the lists for anything missing and recreate those items manually.
5. **Private Rewards.** A Reward that comes in as Private has no assigned players - nobody can
   see or redeem it until you assign them on that Reward's Players Manager.
6. **Unlocking rules.** Rules that reference content inside the same file are re-linked
   automatically. Rules pointing at things *not* in the file (e.g. a category or a Topic from
   another Project) can't be re-linked - set them again if needed.

## Frequently Asked Questions

**Can I move a Project between two accounts I own?**
Yes - that's the main use case. Export from one account, import in the other. Players and
progress are never part of the transfer.

**Why was my file rejected?**
The file must be `.gametize` or `.json`, and no larger than 5 MB. Files created by other systems
won't be recognised.

**Will importing change my existing Topics if I import into a running Project?**
No. Existing Topics, their Content, and player activity are not affected - the import only adds
new items.

**Do scheduled publish times come with the file?**
No. Scheduled publishing and expiry are intentionally excluded so a reused file can't go live at
an unintended time. Set them on the imported content.

**My file came from an older version of the platform - is that OK?**
Yes. Older files simply carry fewer data points; the import still works, and you set anything
new by hand afterwards.

**Can a Moderator import or export?**
No. These tools are for the Project Owner and Project Administrators.

## Related documentation

- [Start a project from a template file](./project-templates.md) - the same import flow, used
  with a template from the public template library.
- [Community Settings](../community/community-settings.md) - the Community appearance
  fields that travel inside the file.
- [Creating and Updating Boards](../community/create-and-update-boards.md) - Community boards
  are *not* included in content files.
- [Managing Players with the User Manager Role](../players/user-manager-role.md) - Players and Teams never come through import/export.

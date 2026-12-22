---
title: Duplicating Projects, Topics, and Content
description: Copy a project, topic, or content item to reuse its structure without rebuilding.
audience: admin
section: content
---

# Duplicating Projects, Topics, and Content

## Overview

**Duplicate** creates a fresh copy of a Project, Topic, or piece of Content so you can
reuse structure and settings without rebuilding from scratch. The original stays as it
is. The copy is independent - changes you make to one never update the other.

After a successful duplicate, you are taken straight to the **new** copy so you can
review and adjust it right away:

| You duplicate | You land on |
| --- | --- |
| A **Project** | The new Project's Topic list |
| A **Topic** | The new Topic's Content list |
| A **Challenge** or **Flashcard** (as-is) | The new item's edit page |

A "Duplicated successfully." message confirms the copy was created.

This guide covers the Duplicate actions available to Project Owners and Project
Administrators in the admin console. It does **not** cover importing or exporting
content files - see
[Importing and Exporting Project Files](../import-export/project-files.md).

## Who Can Duplicate

| Role | Duplicate Project, Topic, or Content |
| --- | :---: |
| **Project Owner** | Yes |
| **Project Administrator** | Yes |
| **Moderator** | No |
| **User Manager** | No |

On screens where Duplicate is not available for your role, the action is hidden.

## Duplicate a Project

1. From the **Dashboard**, open your list of Projects.
2. On the Project you want to copy, choose **Duplicate Project**.
3. Review the confirmation screen. It explains that the copy includes the Project and
   its associated content, and that some things are **not** copied (for example Teams,
   Players in the Project, and voucher codes for Rewards).
4. Confirm with **Duplicate Project**.

**Gametize.com:** the duplicated Project starts on the **Basic Plan**. If the original is
on a paid plan and you want the copy on a similar plan, you will need to upgrade the
duplicated Project's plan after it is created.

You are taken to the **new** Project's Topic list, ready to open
Topics, rename the Project, or continue editing.

> **Note:** Reward **visibility** (Public / Private) is content, so it is copied - a
> Private Reward stays Private in the copy. Player **assignments** for private Rewards
> are player-specific relationships, so they are **not** copied: the duplicated private
> Reward has no assigned players yet, and its player list warns you about that until you
> assign players again.

## Duplicate a Topic

1. Open the Project that owns the Topic (its **Topic List**).
2. On the Topic you want to copy, choose **Duplicate Topic**.
3. Choose which Project the copy should belong to (the same Project or another Project
   you administer), then confirm with **Duplicate Topic**.

You are taken to the **new** Topic's Content list, so you can
review Challenges and Flashcards in the copy straight away.

## Duplicate Content (Challenge or Flashcard)

1. Open the Topic that holds the Content (its Content list - select **Manage Topic**
   on the Topic's card).
2. On the Challenge or Flashcard you want to copy, choose **Duplicate Challenge** or
   **Duplicate Flashcard**.
3. Choose which Topic the copy should go into.
4. Choose how to duplicate:
   - **Duplicate as-is** - creates a matching copy of the same Content type.
   - **Convert Content Type** (marked **Beta** in the admin console) - starts a new item
     of a different type, using the original as a starting point (not offered for every
     Content type, e.g. Personality Quiz and Interactive Widget content).
5. Confirm with **Duplicate Content**.

**If you duplicated as-is**, you are taken to the **edit page** of the new Challenge or
Flashcard so you can fine-tune title, settings, and media immediately.

**If you chose Convert Content Type**, you are taken to a create form for the new type so
you can finish setting it up - the copy is only saved when you submit that form.

> **Note:** duplicating a Video Challenge requires Video Challenges to be available for
> your Project. Where they are not, duplicating one shows an error, and Topics or Projects
> containing Video Challenges are copied without them.

## Moving Content instead of duplicating

Content cards also offer **Move to another Topic**, which relocates the item itself rather
than copying it. It is only offered when your Project has more than one Topic, and not from
Personality Quiz Topics. After moving, you return to the Content list you moved the item
from, with a "Your updates are saved." message. A move keeps the item's completions and
history with it - nothing is duplicated.

## What Duplicate Is For

Use Duplicate when you want to:

- Reuse a Project template for another audience or campaign
- Clone a Topic into another Project you manage
- Clone a Challenge or Flashcard into the same Topic or a different Topic
- Experiment with changes on a copy without touching the live original

## Related documentation

- [Importing and exporting Project files](../import-export/project-files.md)
- [The User Manager role](../players/user-manager-role.md) - User Managers cannot
  duplicate.
- [Flashcard Navigation](./flashcard-navigation.md) - how navigation destinations travel
  with duplicated content.

---
title: Managing Players with the User Manager Role
description: Give staff access to manage the player roster without touching content or settings.
audience: admin
section: players
---

# Managing Players with the User Manager Role

## Overview

The **User Manager** is a low-privilege team role for a Project. It is designed for
community managers, event coordinators, and support staff whose only job is to keep the
list of Players up to date - without giving them the keys to the rest of the platform.

A Project Owner or Project Administrator invites a person as a User Manager. From that
moment on, that person can sign in to the admin console and manage **who** takes part in
the Project - adding, inviting, and removing Players at the Project, Topic, and Team
levels - but they cannot touch the Content itself, the Project's settings, or any of its
reports.

This split means you can delegate day-to-day roster management to non-technical staff
while Content, branding, analytics, and team access administration stay with trusted
administrators.

Here, **Content** means a single item inside a Topic - a Challenge, a Flashcard, or a
Widget.

## Capability Summary

| | User Manager | Project Administrator |
| --- | :---: | :---: |
| Sign in to the admin console | Yes | Yes |
| Open a Project and see its Topic list | Yes | Yes |
| Add, invite, or remove Players in a Project | Yes | Yes |
| Add or remove Players on a Topic roster | Yes | Yes |
| Add or remove Players in Teams (when Teams are enabled for the Project) | Yes | Yes |
| View the Content structure of a Topic | Yes (read-only) | Yes |
| Create, edit, publish, or delete Topics or Content (Challenges, Flashcards, Widgets) | No | Yes |
| Change Project settings, appearance, or branding | No | Yes |
| View analytics or download reports | No | Yes |
| Moderate comments, submissions, or community discussions | No | Yes |
| Award bonus points, redeem rewards, or grant achievements | No | Yes |
| Use the Project Tools / Topic Tools popups beyond player management | No | Yes |
| Use the Inbox or respond to player enquiries | No | Yes |
| Add or revoke other administrators | No | Yes |
| Delete or reset the Project | No | Yes (Owner only) |

**In short:** a User Manager manages *people*, never *Content* or *configuration*.

When a User Manager signs in, the screens are tailored to the role:

- The dashboard shows only the **Manage Project** link on each permitted Project - no
  duplicate, publish, or settings buttons.
- On the Project's Topics page, the Community Manager and Inbox
  buttons are hidden, and the Tools popup only lists the **Player Manager** and
  **Team Manager** entries.
- On a Topic's content page, the Content list is read-only:
  the publish toggle, topic settings, share, New Content, bulk actions, category manager,
  and submissions/claims links are all hidden.
- On the Player lists, the **Resend Invite Email** and **Analytics** row links are hidden - you can add and remove Players, but re-sending invites and viewing player analytics stay
  with administrators.

## Before You Start

- You must have a **Project Owner** or **Project Administrator** account to add a User
  Manager. User Managers cannot invite other User Managers.
- The person you invite must have (or be willing to create) an **administrator account** for your
  platform - the same admin console used by your administrators.
- Team management options appear only when your Project has the **Team** feature turned
  on by its Owner/Administrator. If you do not see Team options, ask a Project
  Administrator.

---

## Part A - For Project Owners & Administrators: Adding a User Manager

Use these steps to grant someone the User Manager role on one of your Projects.

### 1. Open your Project

1. Sign in to the admin console and go to your main dashboard - this
   lists the Projects you are part of.
2. Find the card for the Project the person will help manage and click **Manage Project**
   (the card itself is also clickable).

### 2. Go to the Administrator Manager

1. You are now on the Project's Topics page.
2. Open the **Administrator Manager**. The quickest way is the **Project Tools** button
   (wrench icon) in the floating menu at the side of the screen - choose **Administrator
   Manager**. This opens the Project's team access list, which
   shows the Owner and every Administrator, Moderator, and User Manager on the Project.

### 3. Add the User Manager

1. Click **Add Administrators** (top-right).
2. On the **Grant Administrative Access** form:
   - **Access Type** - choose **User Manager** from the role dropdown.
   - **ID** - enter the person's email address (their account identifier).
   - **Name** - optionally set the display name they will appear with.
   - **Set a Password** - either set a starting password for them, or leave it blank and
     tick **Send an email to the User** so they receive a link to create their own
     password.
3. Click **Grant Administrative Access**.

### 4. Confirm the access

1. You are returned to the **Add Administrator** screen with a confirmation message, and
   the person is now listed in the Administrator Manager with the label **User Manager**.
2. If you chose to send an email, the person receives an invitation to create their
   password and sign in to the admin console. They can sign in as a User Manager once
   their account is active.

> **To remove a User Manager later:** in the Administrator Manager, find their row and click
> **Revoke User Manager Access**. This removes only their role on this Project - it does
> not delete their account.

---

## Part B - For User Managers: Managing Players

As a User Manager you can sign in to the admin console, but you will only see the Projects
you have been given access to, and only the player-management screens.

### 1. Open your Project

1. Sign in and go to your main dashboard.
2. You will see the Projects you are attached to. Each permitted Project shows a
   **Manage Project** link. Click it.
3. You land on the Project's Topics overview. The screen lists
   every Topic in the Project, its Players, and its publishing status - all read-only for
   you, except the player actions described below.

### 2. Manage the Players in a whole Project

1. On the Topics overview, look for the **Player Manager**
   button (top of the screen, next to the Project's title and ID).
2. Clicking it opens the **Player Manager** for the Project,
   which lists every Player who has joined the Project.
3. What you can do here:
   - **Invite Players** - the top-right button opens the invitation screen, where you can
     add a single Player or multiple Players at once, by email address (or by a custom ID,
     if your platform uses that sign-in method).
   - **Remove a Player** - click **Remove from Project** on a Player's row.
   - **Manage a Player's account** - if your platform has player manager tools enabled, a
     **Manage Account** button appears on a Player's row (for example, to reset their
     password).

   > **Note:** the **Resend Invite Email** and per-player **Analytics** links are hidden
   > for User Managers - ask a Project Administrator if you need one.

### 3. Manage the Players on one Topic

Sometimes you want to add or remove a Player on a single Topic rather than the whole
Project.

1. From the Topics overview, scroll to the Topic's card.
2. Click the **Player Manager** link on that card (or the "view all" link next to the
   Player count).
3. This opens the **Player Manager** for that Topic. Use
   **Add Players** to put existing Project Players onto the Topic's roster, or click
   **Remove from Topic** on a Player's row to drop them from just that Topic.

### 4. View a Topic's Content (read-only)

To understand what Players are doing, you may want to see a Topic's Content.

1. From the Topics overview, click **Manage Topic** on the
   Topic's card, or open the Topic from the left navigation.
2. This opens the Topic's content page. You will see the
   Topic header, its Player count, and the list of Content - Challenges, Flashcards, and
   Widgets - inside it.
3. **Note:** this view is read-only for a User Manager. You can see what Content exists
   and how many Players are on the roster, but you cannot add, edit, publish, or delete
   any Content here. To change Content, ask a Project Administrator.
4. To jump to the Players for this Topic, use the **Player Manager** button on the same
   page.

### 5. Manage Team membership

If your Project has Teams enabled, you can move Players between Teams (subject to the
Project's Team settings):

1. Open the Project's Team list: on the Topics overview, click
   the wrench **Project Tools** button and choose **Team Manager** (it appears only when
   Teams are enabled for the Project). This opens the Team Manager.
2. Click **Assign Players to Teams** to add Players to a Team, or open a Team and use
   **Remove from Team** on a Player's row to drop them.

> Teams that your Project does not use will not show these options. If you expect Teams
> and see none, ask a Project Administrator to enable Teams for the Project.

---

## Frequently Asked Questions

**Why can't I add or edit Content?**
Your role is limited to player roster management on purpose. Any change to Topics,
Content (Challenges, Flashcards, or Widgets), or Project settings must be made by a
Project Administrator - this protects the experience your Players see.

**Why do I see a *Manage Project* link but no buttons to publish anything?**
Publishing is an administrator action. As a User Manager, you see the structure but not
the publishing controls.

**A Player was removed from the Project but is still on one Topic. How?**
Removing a Player from the whole Project and removing them from a single Topic are
separate actions. If you removed them project-wide and they still appear on a Topic,
reload that Topic's Player Manager - the roster should reflect the project-wide removal.

**Can a User Manager invite another User Manager?**
No. Only Project Owners and Project Administrators can grant or revoke roles.

**Can I see analytics or reports for the Players I manage?**
Not with the User Manager role. Player-level and project-level analytics are restricted to
administrators.

## Related documentation

The guides below describe tools that are **not** available to the User Manager role,
but explain what your Project Administrators and Moderators handle:

- [Creating and Updating Boards](../community/create-and-update-boards.md)
- [Reordering Boards and Pinning Posts](../community/reorder-boards-and-pin-posts.md)
- [Moderating Board Posts and Comments](../community/moderate-posts-and-comments.md)
- [Community Settings](../community/community-settings.md)

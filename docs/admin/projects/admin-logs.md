---
title: Project Admin Logs
description: A per-project history of administrator actions - who changed what, when, with search, date filters, and a downloadable report.
audience: admin
section: projects
status: general-availability
---

# Project Admin Logs

## Overview

**Admin Logs** is the audit history of one **Project**. It records the **administrative actions**
taken in the project's console - content created or edited, players invited or removed, rewards
issued, settings changed - with the administrator's name and the exact time of each action.

Use it to answer questions like:

- Who changed this Challenge, and when?
- Did someone reset player activity or unpublish the project?
- When were these players invited, and by whom?

Only the **Project Owner** can view the log. It records console (administrator) activity -
**not** player actions such as joining, completing, or commenting as a player.

## Open Admin Logs

1. Open your Project and go to **Project Tools** > **General** > **Admin Logs** (described as
   "View detailed logs of Admin actions.").
2. The page opens titled **Admin Logs**, showing "For Project: *your project name*".

Access depends on your platform:

- **Self-hosted (Enterprise) platforms:** available to the project owner.
- **Gametize.com:** available to the project owner on eligible subscription plans. The tile in
  **Project Tools** is tagged **Unlocked** or **Locked** - a Locked tile takes you to the plan
  page instead of the log. If the tag is missing or unclear, see
  [Project Tools](./project-tools.md) or contact support.

> The **Owner** designation matters: an account you granted administrator access to the project
> can make changes - and those changes appear in the log - but only the owner can **open** the
> log itself.

## What an entry shows

Entries are shown newest first as a timeline of cards, grouped by date. Each card states the
action in a full sentence, for example:

> alice (ID: 7) successfully created a pop-up alert (Title: Welcome)

Each card shows:

- **The administrator** - display name and an ID reference.
- **The action and outcome** - "successfully ..." or "unsuccessfully ...", tagged
  **Successful**, **Warning**, or **Failed**.
- **The time** - e.g. "Tuesday, 05 December at 1.30PM".
- **More Information** - expand the card to see the full details, including any error text under
  a "Something went wrong" note on failed actions.

## What is recorded

The log covers console activity across the project, including:

| Area | Examples of recorded actions |
| --- | --- |
| Content | Creating, editing, deleting, duplicating, publishing, or archiving Topics and Challenges; re-ordering; uploads; pop-up alerts and announcements. |
| Players | Inviting or adding players (individually or by spreadsheet), removing players, awarding or revoking bonus points, completing a Challenge for a player, suspending or deleting accounts, password resets. |
| Rewards | Creating rewards, assigning players, collections and cancellations, reward codes, achievements and credentials awarded or revoked. |
| Moderation | Comments and completions edited or deleted, votes, community/board settings. |
| Settings | Project settings and privacy changes, background and menu customisation, email template edits, admins added or revoked, ownership transferred, activity or content resets, imports and exports. |

Some system events also appear where they act on your behalf - for example, a Topic or Challenge
published by a **scheduled publish** is logged with the creator attributed.

Not recorded:

- **Player activity** - joins, completions, and player comments are not admin actions (use the
  Player Manager and analytics instead).
- **Sign-ins** - administrator logins are not logged here.
- Routine page views - the list shows actions with an outcome, not browsing history.

## Search, sort, and filter

Above the list:

- **Filter by keyword/phrase** - searches the action text, administrator names and emails, and
  error messages. Use **Clear** to reset.
- **Sort** - **Newest Records First** (default) or **Oldest Records First**.
- **Filter results by date/time range** - choose **All Time**, or set **From** and **To** dates
  with time-of-day slots, then **Update**. Dates are based on your platform's timezone (shown
  beside the note).

The list loads in batches - select **Show more results** to keep going. If nothing matches:
"There are no results matching filter/search conditions."

> **[Screenshot placeholder]** - the Admin Logs page with a filtered list and an expanded
> "More Information" card.

## Download a report

Select **Download Report** to export the log. You are taken to the report page - "You can
download the report here or have it sent to you via email" - where you can:

- **Download report** - an Excel file (`Admin Logs.xlsx`) with **Action**, **Errors**, and
  **Timestamp** columns, honouring the date range you filtered by.
- **Send report** - receive the same file by email, where email sending is available on your
  platform.

## How long logs are kept

The console does not automatically purge past entries - the log grows with your project and stays
searchable. Because very old history can accumulate, download a report when you need a guaranteed
long-term record for compliance.

## Things to know

- **Names follow your vocabulary.** The wording of each entry uses the platform's current
  terms (Project, Topic, Challenge, Completion) - on customised platforms these nouns may read
  differently.
- **The log is read-only.** You cannot edit or delete entries.
- **Failed actions appear too.** A change that errored partway is recorded as Failed with the
  error text - useful when something looks half-done.
- **Deleting a user account** removes that administrator's log entries with the account, so
  export reports you need to keep.

## Related documentation

- [Project Tools overview](./project-tools.md) - where Admin Logs sits, and plan gating on
  Gametize.com.
- [Transfer project ownership](../players/transfer-project-ownership.md) - an owner-only action
  that is itself logged.
- [Reset or delete a project](./reset-and-delete.md) - the resets recorded in the log.

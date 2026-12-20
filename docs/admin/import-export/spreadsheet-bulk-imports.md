---
title: Spreadsheet bulk imports
description: Use an Excel file to invite, organise, and reward many players at once.
audience: admin
section: import-export
---

# Spreadsheet bulk imports

## Overview

Many admin lists offer a **Bulk Actions** flow with two ways to select players: picking from
the on-screen list, or **Upload Excel File** - a spreadsheet that describes the whole batch.
When you have hundreds of players to invite, assign, or reward, a spreadsheet is faster and
doubles as your record of the batch.

This guide covers the pattern and lists every project-level spreadsheet import, with the
column format for each.

## Who can use this

The **Project Owner**, **Project Administrators**, and (where the action exists) **Moderators**
with access to the relevant manager. Availability differs per action - for example, inviting
players is administrator-level, while assigning players to teams is also offered to Moderators
and **User Managers** on projects with teams enabled.

## The common format rules

Every spreadsheet import on the platform enforces the same rules, shown on each upload screen:

- The file must be an **Excel file (.xlsx)**. Files with other extensions are rejected, and
  renaming an `.xls` file to `.xlsx` does not work - re-save it instead.
- **One sheet only**, with **no hidden sheets**.
- **No column headers** - except where an upload screen explicitly says headers are required;
  the on-screen sample table always shows the exact layout.
- Any number of rows, each following the sample format exactly.
- Match emails to **existing accounts** where the format says "existing users' email
  addresses" - unknown rows are not created silently.

Upload screens show a sample table of expected values; mirror it before you build your file.

> **[Screenshot placeholder]** - a Bulk Actions popup on the **Upload Excel File** tab showing
> the sample table and **Select a file** / **Upload** controls.

## How a bulk upload works

1. Open the manager (for example the player list or bonus points page) and select the bulk
   action button.
2. In the popup, choose the **Upload Excel File** tab.
3. Follow the on-screen **Spreadsheet Structure** and **Guidelines** for that action.
4. Under **Upload a Spreadsheet**, select **Select a file**, choose your `.xlsx`, then select
   **Upload**.
5. Where offered, tick **Send an email notification...** or **Send push notification...**
   before uploading so players hear about the change.

For destructive actions (for example removing players), the popup adds a confirmation step -
review the list and type **confirm** to proceed.

## Available spreadsheet imports

| Action | Where | Columns (in order) |
| --- | --- | --- |
| Invite players to a project | **Players Manager** -> **Invite Players** -> **Add Multiple Players** | 1. Player name 2. Email 3. Password (optional - a strong one is generated and emailed if left blank) |
| Add players to teams | Teams page -> **Assign Players to Teams** | 1. Email 2. Team name in full (a team is created if the name does not exist yet) |
| Award bonus points | **Bonus Points** page -> bulk action | 1. Email 2. Points 3. Message to player (optional) |
| Award an achievement | Achievement Manager -> bulk award | 1. Existing users' emails |
| Award a certificate | Certificate Manager -> bulk award | 1. Existing users' emails 2. Display name on the certificate (optional - the account name is used if blank) |
| Assign players to a private reward | Rewards Manager -> the reward's players view -> bulk action | 1. Existing players' emails (players must already be in the project) |
| Add redemption codes to a reward | Reward Manager -> the reward's **Codes** page -> **Upload Voucher Codes** | 1. Voucher codes |
| Redeem a reward for players | Reward redemption flow -> bulk action | 1. Player emails 2. Voucher codes |
| Remove players from a project | Player list -> **Remove Players** | 1. Existing players' emails - removing is permanent: the players lose all progress in the project |

Each of these screens restates its own format - when in doubt, read the **Spreadsheet
Structure** panel above the upload box rather than this table.

## Things to know

- **Players must exist first** for most actions. Points, achievements, certificates, reward
  assignments, and removal all reference players **already in your project** (or accounts that
  already exist). Only **Invite players** and **Add players to teams** create records from the
  file.
- **Passwords never overwrite.** If your invite sheet includes passwords, they apply only to
  brand-new accounts; existing players keep their current password. Where the project signs
  players in without passwords, invitations arrive as one-time passcodes instead.
- **Notifications are optional per batch.** Tick (or untick) the email and push options on the
  upload screen; they are greyed out when email or push is not configured for the project.
- **Batches of 50.** For removing players, the screen recommends up to 50 players per batch -
  split larger lists.
- **Unlocking rules still apply.** Bulk-adding content or assigning rewards grants visibility,
  not eligibility - players must still meet each rule.

> **Gametize.com:** bulk-inviting is limited by your subscription's player allowance. If you
> reach the maximum number of ad-free players, the invite screen shows an upgrade prompt and
> bulk invites pause until you upgrade your plan or remove players.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| "Only Excel (.xlsx) files are accepted" | Save the file as `.xlsx` from Excel, not by renaming the extension. |
| Rows are ignored | Remove the header row (unless the screen says headers are required) and check for stray blank or hidden sheets. |
| Some players were skipped | Verify their emails match existing project players exactly - most actions never create accounts as a side effect. |
| A spreadsheet upload fails with a file error | Check the file opens cleanly in Excel, has one visible sheet, and is not corrupt; re-save and retry. |

## Related documentation

- [The user manager role](../players/user-manager-role.md) - delegate roster work, including
  bulk invites.
- [Private rewards](../rewards/private-rewards.md) - bulk-assign players to a private reward.
- [Project Tools overview](../projects/project-tools.md) - where each manager lives.

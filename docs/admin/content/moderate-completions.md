---
title: Moderate Completions
description: Review player submissions, award bonus points, edit or delete completions, and complete Challenges for players.
audience: admin
section: content
---

# Moderate Completions

## Overview

Every time a Player submits a **Completion** to a Challenge, it lands in the
**Moderate Completions** screens. You use them to look over what Players have
submitted and, where needed, to act on it:

- **view and filter** submissions across the whole Project, one Topic, or one Challenge,
- **award bonus points** on top of what the Player earned, using **Admin Vote**,
- **edit** a submission where that is supported,
- **delete** a submission and tell the Player why,
- **complete a Challenge on a Player's behalf**, individually or from a spreadsheet,
- **download a report** of completions.

There is **no approve/reject step**. A Completion counts as soon as the Player
submits it - moderation happens after the fact, and deleting one takes its
points back.

## Who can use this

| Action | Owner | Project Administrator | Moderator | User Manager |
| --- | :---: | :---: | :---: | :---: |
| Open the screens, search, filter | Yes | Yes | Yes | No |
| **Admin Vote** (bonus points) | Yes | Yes | No | No |
| **Edit Completion** | Yes | Yes | Yes | No |
| **Delete Completion** (single or bulk) | Yes | Yes | Yes | No |
| **Complete Challenge for Players** - one player | Yes | Yes | Yes | No |
| **Complete Challenge for Players** - bulk spreadsheet | Yes | Yes | No | No |
| **Download Report** | Yes | Yes | Yes | No |

Where an action is not available to your role, its control is hidden from you or
rejected when used.

## What you need first

- Access to the Project as an owner, administrator, or moderator.
- Some Content in the Project that Players can complete - Flashcards never appear
  here because Players do not complete them.

## Open the moderation screens

You can reach moderation at three levels:

- **Whole Project:** open **Project Tools** (the wrench button on the right edge of
  your Project's screens) and select **Moderate Completions** - "Moderate
  Completions in this Project or award additional Points."
- **One Topic:** open **Topic Tools** on the Topic and select **Moderate
  Completions**, or use the **(completions)** link on the Topic's
  **Published Challenges** figure on its card in the Topic list.
- **One Challenge:** on the Content list, select **(view all)** next to the
  **Completions** figure on the Challenge's card. Moderators additionally get a
  **Moderate Completions** action on the card.

Each screen is headed **Moderate Completions** with a context line -
"Viewing all completions", "Viewing completions in Topic:", or "Viewing
completions to Challenge:".

## Read the completions list

Completions are listed newest first in four columns: **Player**, **Completion**,
**Points**, and **Actions**.

Each row shows:

- the Player's name and avatar (select the name to see all completions by that
  person), with a **Suspended** tag if their account is suspended,
- their **Player ID** and **Email**,
- what they submitted: photo, video, text answer, chosen option(s) for a quiz,
  poll, or prediction, scanned passcode or QR details, or form answers,
- the Challenge completed and the submission time (the Challenge's own
  moderation screen omits the Challenge name, since every row is for it),
- the **Points** earned, shown as `+N`,
- the number of comments on the submission and a **Post Admin Comment** link.

To narrow the list:

- **View completions by:** switches between all Topics, all Challenges, or one
  Topic or Challenge.
- **Filter by player name or email** searches within the current list.
- **Filter by date range** limits rows to **All Time** or a **From** and **To**
  date, applied with **Update**. Dates follow the Project's timezone.

Select **See more completions!** to load older rows.

## Award bonus points with Admin Vote

Owners and administrators can reward an outstanding submission with extra
**Points** on top of what the Challenge awards.

1. On the submission's row, find **Award Admin Vote Points**.
2. Enter the number of points, then select **Admin Vote**. The button becomes
   **Admin Voted**, and the row's `+N` total rises to include your vote.
3. To take the vote back, select **Admin Voted** again - the points are removed.

The Player is notified that an administrator voted their submission up, subject
to the notification settings enabled for the Project. Admin votes are not
limited by the Challenge's per-player vote cap, and one administrator can hold
only one vote per submission.

> **[Screenshot placeholder]** - a completion row with the Admin Vote field and
> button, and the points total updated.

## Edit a completion

For **Standard / Photo** and **Custom Form** Challenges, an existing submission
can be corrected in place:

1. Select **Edit Completion** on the row.
2. Update the photo, text, or form answers - the page shows whose submission you
   are editing, for which Challenge, and when.
3. Select **Save Changes**. You see "Your updates are saved."

Other Challenge types do not offer editing.

## Delete a completion

Deleting removes the submission and **all Points the Player earned from it**. The
Player is told, by email and push if they have those notifications enabled, and
they may complete the Challenge again afterwards (subject to its repeat and limit
settings).

**One submission:**

1. Select **Delete Completion** on the row.
2. Choose why under "Why are you deleting this completion?" - **Spam**, **Nudity
   or pornography**, **Promotes violence or hate speech**, **Double posting**,
   **Does not meet Challenge requirements**, or **Others** (add your own note).
3. Select **Submit**. The popup confirms "The completion has been removed!"

**Many submissions at once:**

1. Select **Delete Completions** under **Bulk Actions:**.
2. Tick the rows to remove (the select-all checkbox covers the rows loaded on
   that page).
3. Choose the reason, as above.
4. On "Please review and confirm", type **confirm** and select **Proceed**. The
   warning spells it out: "Deleted completions and any associated points cannot be
   recovered."

## Complete a Challenge for players

Use this when a Player has done the activity outside the app - an in-person
session, an offline task - and their Completion needs to be recorded manually.

1. Open the Challenge's moderation screen and select **Complete Challenge for
   Players**, or use the same-named link on the Challenge's card in the Content
   list.
2. On the **For a Single Player** side, enter the Player's email under
   **Player's Email (Required)**.
3. Provide the submission the Challenge expects - a photo, text, or the option the
   Player chose. Quiz, poll, and prediction Challenges ask you to **Select an
   Option**; fixed-answer and QR-style Challenges need only the email.
4. Select **Complete Challenge**. You see "You've successfully completed this
   Challenge for your selected users."

The Player earns the Challenge's normal points. If they are not yet in the
Project or Topic, they are added so the Completion can be recorded. A Challenge
that has reached its maximum number of completions will say so and ask you to
raise the limit first.

The spreadsheet route is for owners and administrators; moderators can complete
the Challenge for one player at a time (the upload panel may still render, but
the platform rejects it).

### Bulk completion with a spreadsheet

To complete the same Challenge for many Players at once, upload an Excel file
(`.xlsx`) in the format the page shows you - the columns depend on the Challenge
type:

| Challenge type | Columns |
| --- | --- |
| Standard / Photo | Player's Email, Description/Text, Image URL |
| Video | Player's Email, Description/Text, Video URL |
| Quiz, Poll, Prediction | Player's Email, Option text |
| Fixed answer, QR, Confirmation | Player's Email |
| Custom Form | Player's Email, one column per field, Image URL (if the form allows a photo) |

Rows start under the header row; one sheet per file. Upload the file with
**Select a File:** and then **Upload**. Each row that succeeds completes the
Challenge for that Player; rows that fail are listed with their row number and
the reason (for example an unknown Player, or an option that is not on the
Challenge), so you can fix the file and upload again. See
[Spreadsheet bulk imports](../import-export/spreadsheet-bulk-imports.md) for the
conventions shared by all spreadsheet uploads.

## Download a report

Select **Download Report** on any moderation screen to export an Excel file of
the completions in view - Player name, email, team, Challenge, submission text
and media links, date, and points.

> **Gametize.com:** report download depends on your subscription plan. On plans
> without it, the button does not appear on these screens.

## Things to know

- **Deletion takes points back.** Anything earned from a deleted Completion -
  including quiz correctness points - is removed from the Player's total. Leaderboards
  and reports adjust accordingly.
- **There is no pending queue.** Submissions count immediately; moderation is for
  corrections, not approval.
- **A deleted Completion can be redone.** Unless the Challenge's repeat settings
  prevent it, the Player can submit again after a deletion.
- **Shuffle Mode Topics:** completing a Challenge for a Player there only works
  for Players the Topic assigned that Challenge to - the page warns you of this.
- Analytics pages link straight into filtered versions of these lists, so you can
  start from a Player's score and end up at their submissions.

## Troubleshooting

**I can't find the Admin Vote box.**
It is only shown to owners and administrators. Moderators view and delete
submissions but cannot award bonus points.

**"Complete Challenge for Players" is missing for my Challenge.**
Flashcards and types without a submission step do not offer it. If the page says
"Not supported for this Challenge type yet.", use the Player-facing flow instead.

**Bulk upload rejects my file.**
Use `.xlsx` (not a renamed `.xls`), keep headers in row one, and put data from
row two. Row-level errors are listed after the upload attempt.

## Related documentation

- [Create and manage Content](./manage-content.md) - the Content list where
  completions links live.
- [Project Tools overview](../projects/project-tools.md) - where the Moderate
  Completions tile is.
- [Your project home screen](../projects/project-home.md) - Topics and their
  content counts.
- [Spreadsheet bulk imports](../import-export/spreadsheet-bulk-imports.md) -
  shared rules for uploaded spreadsheets.

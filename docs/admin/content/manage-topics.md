---
title: Manage Topics
description: Create, edit, publish, schedule, categorise, reorder, archive, and delete the Topics in your project.
audience: admin
section: content
---

# Manage Topics

## Overview

**Topics** are groups of content - Challenges and Flashcards - inside your
Project. A Topic is the unit Players browse: they open a Topic, work through its
Content, and earn **Points** as they complete it.

This guide covers the whole Topic lifecycle in the admin console:

- reading and organising the Topic list on your Project's home screen,
- creating a Topic and choosing its type,
- Topic Settings (title, image, privacy, scheduling, assessment, and more),
- publishing, scheduling, locking, categorising, reordering, archiving, and deleting.

Creating the Content inside a Topic is covered separately - see
[Create and manage Content](./manage-content.md).

## Who can use this

| Task | Owner | Project Administrator | Moderator | User Manager |
| --- | :---: | :---: | :---: | :---: |
| View the Topic list | Yes | Yes | Yes | Yes (read-only) |
| Create, edit, publish, duplicate, delete a Topic | Yes | Yes | No | No |
| Manage Topic Categories, reorder Topics | Yes | Yes | No | No |
| Reset Topic Activity | Yes | Yes | No | No |
| Open a Topic's Content list (read-only for User Managers) | Yes | Yes | Yes | Yes |
| Manage a Topic's Player roster (add / remove Players) | Yes | Yes | Yes | Yes |

Controls you do not have rights for are hidden, not greyed out. On some pages a
restricted role instead sees a note such as "Only Administrators can publish this
Topic."

## The Topic list

The Topic list is the body of your Project's home screen, headed **Topic List**,
with the line:

> Topics are groups of content (i.e. Challenges or Flashcards) in your Project.

It is reached by selecting **Manage Project** on a dashboard card - see
[Your project home screen](../projects/project-home.md).

### What each Topic card shows

| Item | Meaning |
| --- | --- |
| Image | The Topic's display image. |
| Title and type | The Topic name plus its type, e.g. "Standard Topic", and the **Topic ID** - quote the ID when contacting support. |
| Status light | **Published** (green), **Not published** (red), **Publish on <date/time>** (red, scheduled), or **Expired** (yellow). |
| Categories | Hashtag chips for each Topic **Category** the Topic belongs to. |
| Players | How many Players have joined, with **(view all)** (shown once Players have joined) to open the Topic's player list. |
| Published Flashcards / Published Challenges | Counts of the Topic's published content. The **(completions)** link (not shown to User Managers) opens [Moderate Completions](./moderate-completions.md) for the Topic. |
| Privacy | **Everyone in Project** or **Invite-only**. |
| Expiry | **Expires <date/time>** once an expiry is set, or **Expired <date/time>**. |
| Locked banner | If the Topic is locked: "Locked Topic: To unlock this, players must complete <other Topic>" - administrators also see a **change unlock rule?** link. See [Lock a Topic](#lock-a-topic). |
| Topic Link | The Player-facing web address, shown once the Topic and the Project are both published. |

### Per-card actions

- **Manage Topic** - opens the Topic's Content list (every role; this is the
  main entry into [Content management](./manage-content.md)).
- **Player Manager** - the Topic's own player list (every role).
- **Analytics** - the Topic's analytics (moderators, administrators, owners).
- **Personality Types** - shown on Personality Quiz Topics only (owners and
  administrators); it opens the page where you define the Topic's personality
  types.
- **Duplicate Topic** - see
  [Duplicate projects, topics, and content](./duplicate.md).
- **Publish / Unpublish** - owners and administrators. When a Topic has no
  content yet, the button is replaced by the hint "Please add at least 1
  Challenge to publish."
- **Archive** - unpublished Topics only (owners and administrators).
- **Delete** - owners and administrators.

### List tools

- **New Topic** - opens the Topic creation hub (see below).
- **Current / Archived** tabs - switch between active Topics and archived ones.
- **Bulk Actions: Reorder Topics** - appears once the Project has more than one
  Topic (see [Reorder Topics](#reorder-topics)).
- **Category filter** - the **All Categories** dropdown narrows the list; with
  no categories yet it notes "You do not have any categories yet."
- **Manage Topic Categories** - opens the category manager (see below).
- **Search** - filter by keyword using the **"Search by keyword/phrase"** box;
  **Clear** resets it.
- **More Topics?** - loads the next page of results.

Empty and archived states say what is going on: "There are no Topics in this
Project yet.", "There are no Topics matching your search keyword/phrase.",
"There are no Topics in this category.", and on the Archived tab, "Your archive
is empty." with the tip "Only unpublished Topics may be archived." Archived
cards offer **Unarchive** and **Delete**.

## Create a Topic

1. On the Topic list, select **New Topic**.
2. On the creation hub, choose a Topic type:
   - **Standard Topic** - "A Standard Topic accommodates all Content types.
     Select this if you want the flexibility to create various types of Content
     in your Topic." Standard Topics accept every content type.
   - **Shuffle Mode Topic** - "Shuffle Mode Topic accommodates most Content
     types except Flashcards. A random set of Challenges will be assigned to
     every player."
   - **Personality Quiz Topic** - "A Personality Quiz Topic only houses
     Personality Quiz Challenges. When players complete this Topic, they will
     receive a 'Personality Type' result."
   Each card has a **Create a ... Topic** button and, where helpful, a
   **Learn more** link to a support article.
3. On the creation form, fill in the basics (see
   [Topic Settings](#topic-settings) for every field): **Image (Optional)**,
   **Title**, **Description (Optional)**, and **Category (Optional)**
   checkboxes.
4. Under **General Settings**, choose **Privacy**:
   - **Everyone in this Project** (default) - visible and accessible to all
     Players with Project access.
   - **Invite-only** - "Only invited players." Players must be invited to the
     Topic before they can see it.
5. Shuffle Mode Topics also ask **No. of Challenges to assign per player:** -
   "Challenges are assigned to the player when he/she views this Topic for the
   first time. You may no longer edit this once players have been assigned
   Challenges in this Topic."
6. **Send New Topic Notifications** is on the create form only. Choose
   **Send email notification.** and/or **Send push notification.** to tell
   Players about the new Topic. Only Players who have joined the Project are
   notified, and nothing is sent while the Project is unpublished. Use email
   notifications sparingly.
7. Select **Save Details**. You return to the Topic list with
   "Your Topic has been created!" For a Personality Quiz Topic, you first land
   on its Personality Types page.

**Start from a template:** when your platform's template library is available,
the hub also offers **Start from a template**, which copies a ready-made Topic.
See [Start from a template](../projects/templates.md).

**Gametize AI:** where content generation is enabled for your platform, the hub
leads with an AI flow - describe the Topic you want and review a drafted
blueprint before it is added. It is off by default today; see
[Create a project with AI](../projects/create-a-project-with-ai.md) for how the
AI drafting flow works.

## Topic Settings

Open **Topic Settings** from **Topic Tools**, or the gear beside a Topic's
title. The page is headed "<Type> Topic Settings". Changes apply once you select
**Save** in the sticky bar (it activates when there is something to save);
leaving without saving warns you.

### Content fields

| Field | Notes |
| --- | --- |
| **Image (Optional)** | Square display image; **Change** reopens the picker. |
| **Title** | Required, up to 100 characters. |
| **Description (Optional)** | Up to 10,000 characters. Shown with the Topic. |
| **Heading (Optional)** | **Beta.** Rich text up to 3,000 characters. "Shown on the content list, activity, and leaderboard pages." Support may vary by web/mobile platform. |
| **Category (Optional)** | Checkboxes for your Topic categories; each shows "(Published)" or "(Unpublished)". |

### General Settings

- **Privacy** - the same **Everyone in this Project** / **Invite-only** choice
  as at creation. Switching to invite-only warns that Players must be invited
  before they can access the Topic.

### Advanced Settings

These appear once the Topic exists (not on the create form):

- **Visibility Settings (Optional)** - **Hide Completed Challenges** (**Beta**):
  "When enabled, players will no longer see completed challenges in the Content
  list for Topic. With no override, this follows the parent Project's Hide
  Completed Topics setting."
- **Interaction Settings (Optional)** - **Show Challenge Completion Pop-up**
  (**Beta**) - a toggle; new Topics created in the admin console start with it
  disabled. When disabled, Players see a short text-only
  message and move on automatically. "The pop-up may still appear when Players
  earn rewards or unlock achievements, even when this setting is disabled."
- **Scheduling Settings (Optional)** - see
  [Schedule publish and expiry](#schedule-publish-and-expiry).
- **Activity Settings (Optional)** - **Allow Activity Reset**: lets Players
  reset their own activity in this Topic.
- **Assessment Settings (Optional)** - Standard Topics only. Set a **Pass
  Percentage**: "Players who earn more than this percentage of the maximum
  points in this Topic will be considered to have passed. Leave blank to
  disable." Pass status appears only in the Topic's analytics and reports,
  never to Players. For fair scoring, make sure all Challenges in the Topic can
  be completed only once.
- **Lock this Topic? (Optional)** - see [Lock a Topic](#lock-a-topic).

## Publish and unpublish

Publishing makes the Topic visible to Players who have access to the Project;
unpublishing hides it again. Nothing is deleted.

- **From the Topic list**: select **Publish** or **Unpublish** on the card.
- **From Topic Settings**: use the sticky **Publish** / **Unpublish** button.
- **From the status bar**: while a Topic is unpublished its screens show a red
  bar, "This Topic is not published yet.", with **Publish your Topic now**.

Confirm the prompt ("You are publishing this Topic. The Topic will now be live
for your Players to access. ... Are you sure you want to proceed?"), and the
action ends with "Published successfully." / "Unpublished successfully."

Two guards protect Players from dead ends:

- **A Topic needs published content.** Publishing requires at least one
  published Challenge or Flashcard ("Your Topic should have at least 1
  published flashcard or Challenge."). Shuffle Mode Topics need at least as
  many published Challenges as the number assigned per player.
- **Lock effects.** If other Topics, Achievements, or Content are locked by this
  one, a popup titled "Some unlocking rules are affected..." lists them before
  you proceed.
- **Project not published yet?** If the Project itself is unpublished, you are
  asked: "The Project is not published yet, so this Topic will stay hidden from
  Players until the Project is published. Would you like to publish the Project
  as well?"

Unpublished Topics are hidden from Players everywhere. On the Project level,
see [Publish and unpublish a project](../projects/publish-and-privacy.md).

## Schedule publish and expiry

Under **Scheduling Settings (Optional)** in Topic Settings:

- **Publish this on:** pick a date (optionally add a time with **Add a publish
  time (Optional):**) and the Topic publishes itself then - "Your Topic will be
  published on this date/time." The card reads **Publish on <date/time>** until
  then. Dates follow your platform's timezone; **Remove** clears the schedule.
  A scheduled Topic publishes automatically only while the Project is
  published, and manually publishing a Topic whose scheduled date has already
  passed clears the stale schedule.
- **Expire this on:** the Topic hides itself from Players after the set date -
  "Players may no longer enter this Topic after this date/time." The card shows
  **Expires <date/time>**, then **Expired <date/time>** once passed. Clearing
  or extending the date restores the Topic; Players who already completed
  things keep their activity.

Content items carry the same two controls - see
[Create and manage Content](./manage-content.md). Schedules are not carried in
project file exports.

## Lock a Topic

Under **Lock this Topic? (Optional)** in Topic Settings:

> Unlock this Topic for a player only when a rule is met.
> This Topic is indicated by a locked icon until the player has fulfilled the
> requirement.

Tick **Yes, make this locked!** and choose
**Unlock this Topic when the player completes:** another Topic in the same
Project. You need at least two Topics before a rule can be set.

- Warnings appear if the trigger Topic is not published yet, or if the Topic is
  invite-only (only invited Players can unlock it).
- Once set, the card shows the locked banner: "Locked Topic: To unlock this,
  players must complete <trigger Topic>" with **change unlock rule?**.
- Players see a locked icon until they complete the trigger Topic. Once
  unlocked for a Player, it stays unlocked even if they reset the trigger.

Content and Rewards have their own lock rules - see
[Lock content](./manage-content.md#lock-content) and
[Private rewards](../rewards/private-rewards.md).

## Manage Topic Categories

Categories group Topics on the Topic list and on Player surfaces. Select
**Manage Topic Categories** on the Topic list to open the **Topic Categories**
popup - "Use categories to better organize your Topics."

- **New Category** opens a small form: **Topic Category Image**,
  **Topic Category Name** (required, up to 100 characters), and
  **Topic Category Description (Optional)**. Select **Create Category** to
  save; you'll see "Your category has been created!"
- Each category card shows its image, name, ID, and description, with a
  publish toggle and **Edit** / **Delete** links.
- **Reorder** switches the popup to drag-and-drop mode - "Drag and drop to
  reorder. Alternatively, you may also use the send to bottom or send to top
  buttons." - and becomes **Save**.
- Deleting asks you to confirm: "This Topic category will be permanently
  deleted. Your existing Topics in this category will still remain, but will no
  longer be tied to a category. This action cannot be undone. ... Are you sure
  you want to proceed?"

Content has its own categories, managed the same way from the Content list -
see [Create and manage Content](./manage-content.md).

## Reorder Topics

1. On the Topic list, select **Reorder Topics** under **Bulk Actions:**.
2. Drag Topics with the handle, or use **Send to top** / **Send to bottom**, or
   enter a number and select **Send to Position**.
3. Select **Save**. Back on the Topic list you see "Your updates are saved."

This order is the order Players see Topics in.

## Archive and delete

**Archive** hides an unpublished Topic from the Topic list while preserving its
content and data: "You are moving this to the archive. Archiving will hide it
from this list but still preserve all its data. ... Are you sure you want to
proceed?" Find it again on the **Archived** tab and select **Unarchive** to
bring it back.

**Delete Topic** is permanent. The confirmation page lists what goes with it -
the Topic's Challenges and Flashcards, Player completions, points earned in the
Topic, and comments - and warns if other Topics or Achievements were locked by
it. Type **confirm** to proceed. Afterwards: "Your Topic has been deleted!"

**Reset Topic Activity** keeps the Topic and its content but clears
Player-generated activity: completions, comments, votes, bookmarks, and the
Topic's points. The same type-to-confirm safeguard applies, and you'll see
"Topic activities have been reset!" In Shuffle Mode Topics it also un-assigns
Challenges, so Players get a fresh random set next time they open the Topic.

Project-wide reset and deletion live in
[Reset or delete a project](../projects/reset-and-delete.md).

## Things to know

- **Publish order matters.** Players only see a Topic when both the Project and
  the Topic are published, and only published Content inside it.
- **Invite-only Topics need invitations.** Use the Topic's **Player Manager**
  to invite Players; otherwise "Everyone in this Project" Topics are visible to
  all Players with Project access.
- **A Topic's type cannot change after creation.** Create the type you need;
  you can duplicate a Topic's content into a new one - see
  [Duplicate projects, topics, and content](./duplicate.md).
- **Timed Topics** are not currently available when creating a Topic.
- **Deleting cannot be undone**; archiving can. If you only want a Topic out of
  the way, archive it.

## Troubleshooting

**I can't publish my Topic.**
It needs at least one published Challenge or Flashcard first. Shuffle Mode
Topics also need at least as many published Challenges as the number assigned
per player - the status bar tells you which.

**Players can't see my published Topic.**
Check the Project is published, the Topic's **Privacy** allows their access,
and the Topic is not locked behind an unlock rule they haven't met.

**The reorder option is missing.**
**Reorder Topics** appears only when the Project has more than one Topic.

## Related documentation

- [Create and manage Content](./manage-content.md) - the Content list inside a
  Topic, and an overview of the content types.
- [Flashcards](./flashcards.md) - informational content for your Topics.
- [Moderate Completions](./moderate-completions.md) - review Player submissions.
- [Duplicate projects, topics, and content](./duplicate.md)
- [Your project home screen](../projects/project-home.md)
- [Publish and unpublish a project](../projects/publish-and-privacy.md)
- [Project Tools overview](../projects/project-tools.md)

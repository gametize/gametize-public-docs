---
title: Create and manage Content
description: Browse the Content list, add Challenges and Flashcards, and use the shared settings that control points, repeats, limits, and messages.
audience: admin
section: content
---

# Create and manage Content

## Overview

**Content** is what Players interact with inside a **Topic**: **Challenges**
(which Players complete for **Points**) and **Flashcards** (information only).
The **Content list** - the page you reach by selecting **Manage Topic** on a
Topic card - is where you create, publish, reorder, and look after all of it.

This guide covers:

- reading, searching, and bulk-managing the Content list,
- the **New Content** picker and what each content family is for,
- the settings shared by every content form: points, repeat frequency,
  limits, scheduling, completion messages, and more.

The step-by-step forms for each individual Challenge type share the settings
described below, plus their own type-specific fields. Flashcards have their own
guide in [Flashcards](./flashcards.md).

## Who can use this

| Task | Owner | Project Administrator | Moderator | User Manager |
| --- | :---: | :---: | :---: | :---: |
| View the Content list | Yes | Yes | Yes | Yes (read-only) |
| Create, edit, publish, duplicate, move, archive, delete Content | Yes | Yes | No | No |
| Reorder / Publish / Unpublish / Expire bulk actions | Yes | Yes | No | No |
| Manage Content Categories | Yes | Yes | No | No |
| Complete Challenge for Players | Yes | Yes | Yes | No |
| Moderate Completions | Yes | Yes | Yes | No |
| Analytics | Yes | Yes | Yes | No |

Controls are hidden when your role cannot use them.

## The Content list

Open a Topic's list from the Topic list (**Manage Topic**). The page header
shows the Topic's ID, title, and type (**Standard**, **Shuffle Mode**, or
**Personality Quiz** on current platforms), with entry buttons for **Settings**,
**Share this Topic**, **Player Manager**, and **Topic Tools**.

> **Gametize.com:** the Content list's empty-state messages use the older word
> "Challenges" - for example "There are no Challenges in this Topic." - where
> Enterprise says "Content". Both platforms also show "See more Challenges!" on
> the Archived tab. They all mean the same thing.

### What each content card shows

| Item | Meaning |
| --- | --- |
| Title and type | The item's name plus its type label, e.g. "Standard Challenge", "Quiz (Single Attempt)", "Flashcard", and the **Content ID**. |
| Status light | **Published** (green), **Not published** (red), **Publish on <date/time>** (red, scheduled), **Expired** (yellow). |
| Categories | Hashtag chips for the item's Content categories. |
| Locked banner | For locked items: "Locked Challenge: To unlock this, players must complete <trigger>" with **change unlock rule?** - see [Lock content](#lock-content). |
| Players viewed | How many Players have opened the Challenge, with a note that this counts opens, not completions. |
| Completions | How many times it has been completed; **(view all)** opens [Moderate Completions](./moderate-completions.md). |
| Players assigned | Shuffle Mode Topics only: "N Players assigned (view all)" - each Player gets a random set of Challenges. |
| Repeat line | "Players may do this only once / anytime / hourly ..." per the item's repeat setting. |
| Expiry flags | **Expires <date/time>** / **Expired ...**, and "Max N points daily" on Custom Behavior content only. |
| Content Link | The Player-facing web address, shown once the content, Topic, and Project are all published. |

Select **... more info?** on a card for a summary of its settings: general
settings, current status, expiry date, repeat status, time delay, points
settings (per completion, per vote, speed points, team bonus), and the locking
rule.

### Per-card actions

- **Edit Challenge / Edit Flashcard** - opens the item's form.
- **Publish / Unpublish** - see [Publish content](#publish-content).
- **Duplicate Challenge / Duplicate Flashcard** - copy as-is or convert to
  another type; see [Duplicate projects, topics, and content](./duplicate.md).
- **Move to another Topic** - relocate the item within the Project.
- **Complete Challenge for Players** - record completions on a Player's behalf;
  see [Moderate Completions](./moderate-completions.md).
- **Moderate Completions / Moderate Comments** - moderator shortcuts.
- **Analytics** - the item's own analytics.
- **Set an Outcome** - Prediction Challenges only: reveal the correct
  prediction, so Players whose pick matched earn their points.
- **Get QR code** - QR Code Challenges only.
- **Archive** - unpublished items only; **Unarchive** and **Delete** are on the
  Archived tab.
- **Delete** - permanent removal, confirmed by a success message
  ("Your content has been deleted!").

Flashcards offer the same list actions (edit, publish, duplicate, archive) but
never completions actions - Players do not complete Flashcards.

### Search, filters, tabs, and pages

- **Search by keyword/phrase** narrows the list; **Clear** resets it.
- **Content category filter** narrows by category.
- **Current / Archived** tabs split active items from archived ones.
- **See more Content!** loads further items.
- Empty states: "There are no Content in this Topic.", "There are no Content
  matching your search keyword/phrase.", and on the Archived tab "Your archive
  is empty." with the tip "Only unpublished Challenges and Flashcards may be
  archived."

### Bulk Actions

With more than one **Challenge** in the Topic, owners and administrators get a
**Bulk Actions:** bar (Flashcards do not count toward this):

- **Reorder Content** - drag items into the order Players see, or use send-to-top
  / send-to-bottom.
- **Publish Content / Unpublish Content** - select rows (or all matching items)
  and apply in one go.
- **Expire All Content** - expires every Challenge in the Topic at once. The
  confirmation warns: "Your Players will not able to complete these Challenges
  once they are expired." Prediction Challenges expire without a result set
  (no extra points are awarded). Flashcards are never expired by this action.
  It is not offered in Shuffle Mode Topics.

## Create content

1. On the Content list, select **New Content**. (In Shuffle Mode Topics the
   button is **New Challenge** and goes straight to the Challenge type list.)
2. The popup asks **"What content do you want to create today?"** Choose a
   family:

| Option | When it appears | What it is |
| --- | --- | --- |
| **Challenge** | Standard and Shuffle Mode Topics | Actionable items Players complete for points - "Examples of Challenges include Photo Challenges, Quizzes, Polls and QR Code Challenges." |
| **Flashcard** | All Topic types except Shuffle Mode | "Flashcards are purely informative and players will not be able to earn any points from them." See [Flashcards](./flashcards.md). |
| **Interactive Widget** | Standard Topics, where widgets are enabled | Point-earning mini-games and video tasks. |
| **Personality Quiz Challenge** | Personality Quiz Topics only | One quiz question feeding the Topic's personality result. Requires at least one personality tag first - the popup offers a **Create your personality tags** button until one exists. |
| **Create with AI** | Where AI generation is enabled (off by default) | "Describe it once - preview the AI draft before anything is added." |

3. Choosing **Challenge** opens **"What type of Challenge do you want to
   create?"** - a card per type with a one-line description and a note of the
   points it typically awards (most cards read "Points Earnable: 10 (Points are
   Customizable)"; Quiz cards show points for correct and wrong answers, while
   Prediction and Form cards vary by option or question). All types show
   under **"Available on All Platforms (Web + Mobile)"**. Where multi-option
   questions are enabled on your platform, Quiz, Poll, and
   multiple-attempt Quiz cards open a second popup asking
   **Single-Option Selection** or **Multiple-Option Selection**.
4. Select a type; its create form opens. The shared settings are walked through
   below; each type also carries its own fields.

Type availability depends on the Topic:

- Two types are greyed out in Shuffle Mode Topics - **Prediction** and
  **Multiple-Attempt Quiz** - with "This Challenge type is not available for the
  current Topic type." **Interactive Widget** is not offered there at all,
  because every item in a Shuffle Topic must be a completable Challenge.
- **Video Challenges** are not offered by default; enablement comes from your
  platform.
- Where the template library is enabled, the Challenge screen also has a
  **Select from a Challenge Template** tab; see
  [Start from a template](../projects/templates.md).
- To see the types in action, the popup links **view our demo**.

> **Gametize.com:** the Video Challenge card is hidden entirely when the type
> is off. On Enterprise platforms the card shows greyed out with a note to
> contact support.

## Common settings on every content form

All Challenge forms share the same blocks - some types add their own fields or
lock certain settings (for example, quizzes replace **Per completion:** with
correct/incorrect point fields, and fixed-answer Challenges are always limited
to one completion at a time).

### The basics

- **Featured Image (Optional)** - square image shown on the content list.
  Toggle **Show image on the Content screen:** Enabled / Disabled. JPG, PNG,
  or GIF; keep it under 0.5 MB for fast loading, and the platform rejects
  files over 1.5 MB.
- **Title** - required, up to 300 characters.
- **Description (Optional)** - rich text up to 10,000 characters; shown when
  Players open the item for detail.
- **Embed External Media (Optional)** - attach a media link
  (**URL to Embed:**, must start with `https://`; `http://` links will not
  render) - or, where the File Manager is configured, pick from
  **Select from File Manager** instead. See
  [File Manager](../import-export/file-manager.md).
- **Category (Optional)** - checkbox list of your Content categories.

### Points Settings

- **Per completion:** the points earned for one Completion. Default **10**;
  fully customisable (quizzes replace it with **Per correct completion:** and
  **Per incorrect completion:**).
- **Per vote by other players:** (Optional) points a Player earns each time
  another Player votes their submission. Vote points can be capped separately
  with **Cap vote points at (Optional):**.
- **Speed Points (Optional)** - "Award additional points to the first __
  players who complete this." Set **No. of players to award speed points:**
  and **Points to award:**. Speed points never apply retroactively to earlier
  completions.
- **Team Bonus Points (Optional)** - Projects with Teams only. Award bonus
  points to every team member once a **Number of players** or **Percentage of
  team** threshold completes the Challenge.
- **Cap overall points at (Optional)** - the maximum total a single Player may
  earn from this item (default **Unlimited**). "If a player reaches this cap,
  he/she will no longer be able to complete this." Caps are separate for
  completions and votes.
- A live counter on the form shows "Players may earn up to N points per
  completion" from your settings, and the **Includes / Excludes** lines spell
  out what is counted. If your cap is lower than what one completion can earn,
  the form tells you to raise the cap or reduce the point values.
- Changing points on a live item reveals the notice "Updated points will apply
  only to new completions."

### Completion Settings

- **How often may players do this?** - **Only once** (default), **Anytime**,
  **Every hour**, **Every 12 hours**, **Every 24 hours**, **Every week**, or
  **Every month**, based on the Player's last completion. New items are
  one-and-done unless you change this; some types lock the setting to once.
- **Message to show after this is completed:** the feedback text Players see
  (quizzes have separate correct/incorrect messages).
- **Character limit for Completions:** cap the text Players may submit.
- **Private completions:** "Hide the content of player completions" - other
  Players see only the submitter's own.
- **Limit completions to Admins:** "Only admins may post completions on behalf
  of players" - useful for offline activity.

### Scheduling and Frequency Settings (Optional)

- **Time delay before completions are allowed:** N seconds after the Player
  opens the item, preventing instant tap-through.
- **Maximum completions allowed:** the item "will expire when the total number
  of completions reaches this limit."
- **Publish this on:** schedule a future publish date/time.
- **Expire this on:** "Players may no longer complete this after the set
  date/time." Clearing or extending the date restores it.
- Both follow your platform's timezone; the publish date cannot be later than
  the expiry date.

### Notifications (create forms only)

**Send notifications?** - **Send email notification.** and/or **Send push
notification.** when the item is created. Only Players already in the Topic are
notified, and nothing is sent while the Project or Topic is unpublished.

### Event Information (Optional)

Give the item a real-world event: **Event Date:** start and optional end (with
calendar times) so it appears in the content calendar view, and **Embed a Map**
to drop a **Location:** pin (where maps are enabled on your platform).

### Lock content

Under **Lock this Content? (Optional)**:

> Unlock this content for a player only when a rule is met.
> This content is indicated by a locked icon until the player has fulfilled the
> requirement.

Tick **Yes, make this locked!** and pick a rule:

- **Complete this challenge at least ___ times**, or
- **Earn at least ___ points in this challenge** - applied to a specific
  Challenge in this Topic.

Locked content is hidden from Players until the rule is satisfied. Once a
Player has unlocked an item, it stays unlocked for them. If the trigger item
is unpublished, the form warns you to publish it so the rule actually works.
Unlock rules are not offered in Shuffle Mode Topics.

## Publish content

Publishing a Challenge or Flashcard makes it visible to Players in a published
Topic of a published Project. Unpublishing hides it again without deleting
anything.

- Use **Publish** / **Unpublish** on a card, or the sticky buttons on the
  item's edit page, and confirm - "Published successfully." /
  "Unpublished successfully."
- Bulk publish/unpublish is available from **Bulk Actions:**.
- If other content is locked by the item you are unpublished, the popup
  "Some unlocking rules are affected..." lists what will also be hidden.
- An unpublished item in a published Topic is simply not offered to Players;
  completions and history are kept.

## Edit an item that Players have completed

Content types with options (quizzes, polls, predictions, forms, option-based
widgets) lock down once completions exist, because answers that changed after
the fact are unfair:

- Quiz/poll/prediction options: "You may no longer edit your options. Players
  have already completed your Challenge, and changing the answers is not fair
  to them."
- Form Challenges: "Players have completed this, be careful when changing
  these form fields!"
- Spin the Wheel / Scratch Card: "You may add new options but not modify
  existing ones."

The advice in each case: delete the existing completions (see
[Moderate Completions](./moderate-completions.md)) or duplicate the item and
rebuild options on the copy. Points and cap changes stay allowed but only
apply to new completions. Single-attempt and multiple-attempt quizzes can be
converted between each other from the edit form ("No completions will be
deleted.").

## Manage Content Categories

Content categories are managed the same way as Topic categories, from the
Content list:

1. Select **Manage Content Categories** to open the **Content Categories**
   popup - "Use categories to further organize your Challenges and flashcards."
2. **New Category** opens the form: an optional category image, **Content
   Category Name** (required), **Content Category Description (Optional)** -
   then **Create Category**.
3. Each category card has a publish toggle, **Edit**, and **Delete**; the
   **Reorder** switch enables drag-and-drop with send-to-top / send-to-bottom.
4. Deleting keeps your content: existing items simply lose that category tag.

Use the category dropdown to filter the list; items show their categories as
hashtag chips on their cards.

## Archive content

Only **unpublished** items can be archived, and archiving is reversible:

- Select **Archive** on an unpublished card - "You are moving this to the
  archive. Archiving will hide it from this list but still preserve all its
  data."
- Archived items appear under the **Archived** tab, where you can search them
  and select **Unarchive** or **Delete**.
- Unarchived items come back unpublished; publish them again when you want
  Players to see them.
- If an archived item was scheduled to publish, the tab warns you to unarchive,
  unpublish, and re-archive.

## Things to know

- **New content is published as soon as you save it** - unless you set a
  scheduled publish date, in which case it stays hidden until that date
  arrives. (Topics are the opposite: a new Topic needs publishing.)
- **Default points are 10 per completion** (quizzes: 10 correct, 0 wrong);
  every type lets you change them.
- **Players only ever see content that is published inside a published Topic
  inside a published Project.** All three gates apply.
- **Deleting is permanent**; archive instead if you might want the item back.
- **Point changes are never retroactive** - edits apply to new completions and
  votes only.
- Where a control depends on your platform's configuration - File Manager
  embeds, maps, AI drafting, templates - see the linked guides for
  availability.

## Troubleshooting

**Players can't see my published Challenge.**
Check the Topic and Project are also published, the item's publish date has
arrived, it has not expired or hit its completion limit, and any unlock rule
is satisfiable.

**The options on my quiz are greyed out.**
Players have already completed it - see
[Edit an item that Players have completed](#edit-an-item-that-players-have-completed).

**"Expire All Content" is missing.**
It is not offered in Shuffle Mode Topics.

**I see "Challenges" instead of "Content" in places.**
Some screens still use the older word; the meaning is identical. On
Gametize.com the Content list's empty states use "Challenges" (see the note
above).

## Related documentation

- [Manage Topics](./manage-topics.md) - the Topics that hold your content.
- [Flashcards](./flashcards.md) - informational content.
- [Flashcard navigation](./flashcard-navigation.md) - linking a Flashcard
  onward.
- [Moderate Completions](./moderate-completions.md) - review and adjust
  Player submissions.
- [Duplicate projects, topics, and content](./duplicate.md)
- [Start from a template](../projects/templates.md)
- [File Manager](../import-export/file-manager.md)

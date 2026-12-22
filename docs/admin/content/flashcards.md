---
title: Flashcards
description: Add informational content to your topics that players read without earning points, and publish, schedule, and organise it like other content.
audience: admin
section: content
---

# Flashcards

## Overview

A **Flashcard** is a piece of **Content** that Players read but do not complete.
Use Flashcards for anything informational: introductions, guidelines, rules,
training material, safety notes, or context that sits beside your Challenges.

The content picker describes the type in one line:

> Use flashcards to display introductions, guidelines, educational content or
> anything you wish. Flashcards are purely informative and players will not be
> able to earn any points from them.

Because there is nothing to submit, a Flashcard has **no points settings** and
never appears in completion counts or moderation lists. Each Flashcard lives in
one **Topic**, alongside that Topic's Challenges.

## Who can use this

| Task | Owner | Project Administrator | Moderator | User Manager |
| --- | :---: | :---: | :---: | :---: |
| See Flashcards in the Content list | Yes | Yes | Yes | Yes (read-only) |
| Create, edit, publish, duplicate, archive, delete | Yes | Yes | No | No |

## Create a Flashcard

1. Open the Topic on its Content list - see
   [Create and manage Content](./manage-content.md).
2. Select **New Content** and choose **Flashcard** in "What content do you
   want to create today?" (Flashcards are not offered in Shuffle Mode
   Topics.)
3. Fill in the form - **New Flashcard**:

| Field | Notes |
| --- | --- |
| **Featured Image (Optional)** | Shown on the content list. "This image will be displayed in Content List Screen." Toggle **Show image on the Content screen:** Enabled / Disabled. JPG, PNG, or GIF, kept under 0.5 MB where possible (files over 1.5 MB are rejected). |
| **Title** | Required, up to 300 characters. |
| **Description (Optional)** | The card's main text, up to 10,000 characters. "This will be displayed when players tap/click in to view more information. You can add as many details as you wish here." |
| **Embed External Media (Optional)** | Attach media by **URL to Embed:** (must start with `https://`) or, where the File Manager is configured, **Select from File Manager**. |
| **Category (Optional)** | Tag the Flashcard with your Content categories. |

4. Expand **Advanced Settings** for the optional sections:
   - **View Settings (Optional)** - **Publish this on:** schedules the
     Flashcard to publish at a date/time you choose. Flashcards have no
     expiry date.
   - **Lock this Content? (Optional)** - hide the Flashcard until a Player
     meets an unlock rule; see
     [Lock content](./manage-content.md#lock-content).
   - **Event Information (Optional)** - give it an **Event Date** (and map
     **Location** where maps are enabled) so it appears in the content
     calendar.
   - **View Navigation (Optional)** - link the Flashcard to one next-step
     destination. See [Flashcard navigation](./flashcard-navigation.md).
5. On the create form only, **Send New Content Notifications** offers
   **Send email notification.** and **Send push notification.** - only Players
   who have joined the Topic are notified, and only if the Project and Topic
   are published.
6. Select **Save Details**. You see "Your flashcard has been created!" and the
   Flashcard appears as **Published** in the Content list - unless you set a
   publish date, in which case it shows **Publish on <date/time>** until then.

## Publish and schedule

Flashcards follow the same visibility rules as Challenges - Players see them
only when the Flashcard, its Topic, and the Project are all published.

- Publish or unpublish from the card (**Publish** / **Unpublish**) or the
  sticky buttons on its edit page; bulk publish from **Bulk Actions:** works
  too.
- A scheduled Flashcard shows **Publish on <date/time>** until its date
  arrives, then publishes itself automatically (Project and Topic must be
  published).
- Flashcards never expire: **Expire All Content** and expiry dates do not
  apply to them.
- The Topic card's **Published Flashcards** figure counts the Topic's published
  Flashcards.

## Look after Flashcards

- **Edit:** open a card's **Edit Flashcard** action; the form matches the
  create form plus a sticky **Save** / **Publish** / **Unpublish** / **Delete**
  bar.
- **Duplicate:** **Duplicate Flashcard** copies it into the same or another
  Topic - see [Duplicate projects, topics, and content](./duplicate.md).
  Navigation links travel with the copy.
- **Archive:** unpublished Flashcards can be archived and unarchived from the
  **Archived** tab - "Only unpublished Challenges and Flashcards may be
  archived."
- **Delete:** permanent; the confirmation page lists the comments and votes
  that go with the Flashcard. Success: "Your content has been deleted!"

## Things to know

- **No points, no completions.** Flashcards cannot award **Points** and are
  excluded from [Moderate Completions](./moderate-completions.md) and
  completion counts. If you want a read-then-prove-it flow, pair a Flashcard
  with a Challenge - optionally locked behind it.
- **One Flashcard is one card.** There is no deck or collection object; group
  related Flashcards by putting them in the same Topic or Content category.
- **Navigation is optional and single.** Each Flashcard can link to no
  destination or exactly one; Players on web and mobile cannot follow the link
  yet - see [Flashcard navigation](./flashcard-navigation.md) for current
  availability.
- Flashcards are not offered in Shuffle Mode Topics, where every item must be
  a completable Challenge.

## Troubleshooting

**The Flashcard isn't showing for Players.**
Check it is published, its Topic and the Project are published, and any unlock
rule on it is satisfiable.

**I can't set points on a Flashcard.**
You can't - Flashcards are informational by design. Use a Challenge (for
example a Confirmation Challenge) when Players should earn something.

**"Expire this on:" is missing.**
Flashcards have a scheduled publish date but no expiry. Unpublish them when
they should stop showing.

## Related documentation

- [Create and manage Content](./manage-content.md) - the Content list and
  shared settings, including an overview of the Challenge types.
- [Flashcard navigation](./flashcard-navigation.md) - link a Flashcard to a
  next step.
- [Manage Topics](./manage-topics.md) - the Topics that hold Flashcards.

---
title: Flashcard Navigation
description: Link a Flashcard to one next-step destination inside your Project, or to a web page.
audience: admin
section: content
status: limited-availability
---

# Flashcard Navigation

## Overview

**Navigation** is an optional setting on a **Flashcard** that links it to one destination inside
your Project. Instead of a Flashcard being a dead end - read the card, close it, move on - you can
point Players at the next thing they should do: a Topic, a specific Challenge, a Category, one of
the built-in screens (Rewards, Teams, Leaderboard, and so on), or an external web page.

Typical uses:

- **Next-step guidance** - an informational Flashcard explains a rule, then links to the Challenge
  that puts it into practice.
- **Signposting** - a welcome or orientation Flashcard links to the Activities list, Teams, or the
  Project Home.
- **Grouping** - link to a Category so Players can browse everything related to one theme.
- **Going outside the Project** - link to a policy page, booking form, or other web address.

Each Flashcard can have **no destination or exactly one**. Navigation is set per Flashcard, is
completely optional, and changes nothing else about how the Flashcard behaves.

> **Availability:** Navigation is **available now in the admin console** - you can set, change,
> and review destinations on any Flashcard, and they survive duplication and file export/import.
> **Player web and the mobile apps do not yet show a navigation control on Flashcards**, so Players
> cannot use the destination yet. The destination is already returned by the Player API in the
> Challenge's detail response, so a custom integration built on the API can use it today. Player
> app support is planned; there is no announced date. You can
> prepare navigation today and it takes effect for Players when their apps support it. See
> *What Players see today* below.

This guide covers the Navigation setting in the Flashcard create and edit screens, how it behaves
when you duplicate or export/import content, and the rules that decide which destinations are
offered.

---

## Who can configure this

| Role | Add or change Flashcard Navigation |
| --- | :---: |
| **Project Owner** | Yes |
| **Project Administrator** | Yes |
| **Moderator** | No |
| **User Manager** | No |

Navigation is edited on the Flashcard itself, so you need the normal rights to create or edit
Content in the Project.

---

## Part 1 - Adding navigation to a Flashcard

You can set navigation while creating a Flashcard, or add it later on an existing one.

### 1. Open the Flashcard

**New Flashcard** - on the Topic's Content page, select **New Content** and choose
**Flashcard**.

**Existing Flashcard** - on the Content page, open the Flashcard's edit page (select it from the
Content list).

### 2. Find the Navigation section

Scroll to **Advanced Settings** on the Flashcard form. The **Navigation** section sits below
**Lock this Content?** and **Event Information** (and the **View Settings** schedule section),
and is collapsed by default on a new Flashcard:

> **View Navigation** *(Optional)*

Select it to expand the section. On a Flashcard that already has a destination, the section opens
expanded and shows what is saved.

> **[Screenshot placeholder]** - Flashcard edit form, Advanced Settings area, with the collapsed
> **View Navigation (Optional)** toggle highlighted.

### 3. Choose the destination type

The section opens with a single selector, defaulting to **No navigation**. Its options are:

- **No navigation** (the default - nothing is linked)
- **Topic**
- **Topic Category**
- **Challenge**
- **Challenge Category**
- **Activities**
- **Achievements**
- **Teams**
- **Rewards**
- **Boards**
- **Community**
- **Leaderboard**
- **Leaderboard Overview**
- **Project Home**
- **URL (new tab/window)**
- **URL (same tab/window)**

As soon as you pick a type, the matching control appears beside the selector. Only one control is
shown at a time.

> **[Screenshot placeholder]** - the Navigation section with the type selector open, showing the
> full option list.

### 4. Pick the destination

- For **Topic**, **Topic Category**, **Challenge Category**, and **Challenge**, use the dropdown
  that appears and choose the item.
- For **URL** types, type the address into the text field.
- For the built-in screens (**Activities**, **Achievements**, **Teams**, **Rewards**, **Boards**,
  **Community**, **Leaderboard**, **Leaderboard Overview**, **Project Home**), there is nothing
  else to set. The section notes: *"Opens a built-in screen in this Project."*

Destination dropdowns show each item with a status dot and its reference number, the same style used
by Map hotspots:

> *(green dot)* Week 1 - Onboarding (ID: 101)
> *(red dot)* Pending Review (ID: 118)

- A **green dot** means published, a **red dot** means currently unpublished. Unpublished items stay
  listed so you can prepare links ahead of launching them.
- **Challenge** choices are grouped by the Topic that owns each Challenge.
- Every dropdown lists only content that belongs to **this Project**.

> **[Screenshot placeholder]** - the Navigation section with **Topic** selected and the Topic
> dropdown open, showing published/unpublished dots and IDs.

### 5. Save

Save the Flashcard as usual. If a required choice is missing, the form stops and tells you what to
pick - for example *"Please select a destination Topic."* - and your selection is preserved so you
do not have to start again.

---

## Part 2 - Supported destination types

| Destination | What it needs | Where it takes the Player |
| --- | --- | --- |
| **Topic** | Pick a Topic | That Topic's Content list |
| **Topic Category** | Pick a Topic Category | The list of Topics in that Category |
| **Challenge** | Pick a Challenge | That Challenge (its normal open/answer flow) |
| **Challenge Category** | Pick a Challenge Category | The Challenges in that Category |
| **Activities** | Nothing further | The Project's activities / completed-content list |
| **Achievements** | Nothing further | The Project's Achievements list |
| **Teams** | Nothing further | The Teams screen |
| **Rewards** | Nothing further | The Rewards store |
| **Boards** | Nothing further | The Boards list |
| **Community** | Nothing further | The Community / discussion feed |
| **Leaderboard** | Nothing further | The Leaderboard |
| **Leaderboard Overview** | Nothing further | The Leaderboard overview screen |
| **Project Home** | Nothing further | The Project's own home screen |
| **URL (new tab/window)** | The web address | The address, opened separately from the app |
| **URL (same tab/window)** | The web address | The address, in place |

Notes on specific types:

- **Topic vs Topic Category vs Challenge Category.** A *Topic Category* groups Topics; a *Challenge
  Category* groups Challenges within Topics. They are different lists - pick the type that matches
  how the category is used.
- **Built-in screens.** These are the Player app's standard pages. Whether a screen is meaningful
  depends on your Project settings - for example a Teams link only makes sense if Teams are enabled,
  and Boards/Community only if discussions are enabled.
- **URLs.** The address must start with `http://`, `https://`, or `www.`, and is limited to 500
  characters. Use the new-tab option when you want Players to keep the Project open behind the link.
- The destination list mirrors the types used by Map hotspots, so the two features are easy to keep
  consistent - with small differences: the Flashcard selector also offers **Boards** and
  **Leaderboard Overview**, and Maps only offer **Project Home** on Topic-level maps. Flashcard
  Navigation has **no** position, size, or label settings - those belong to Maps only.

---

## Part 3 - Changing or removing navigation

**To change a destination** - open the Flashcard, expand **Navigation**, and either pick a different
item in the same dropdown or switch to a different destination type. Changing the type
automatically clears the previous choice, so a saved destination is never left half-applied.

**To remove navigation** - open the Flashcard, set the type selector back to **No navigation**, and
save. The link is deleted outright; the Flashcard returns to the plain, no-destination behaviour it
had before you configured it. Nothing else on the Flashcard is affected.

> **[Screenshot placeholder]** - an edit form with an existing **Topic** destination, then the same
> selector switched to **No navigation**.

Repeating the process (edit, change, revert) always leaves exactly one destination - or none - never
a buildup of old ones.

---

## Part 4 - What Players see today

Being straight with your audience about this avoids confusion:

| | Available now | Waiting on the Player app update |
| --- | --- | --- |
| Configure and save a destination in the admin console | Yes | - |
| Destination survives duplication, and file export/import | Yes | - |
| Destination kept intact and ready for Player apps | Yes | - |
| A visible button or link on the Flashcard inside Player web / mobile | Not yet | Planned |

The one exception: the destination is already served through the Player API on the Challenge's
detail response, so integrations built directly on the API can read it now.

So right now, Players will not notice anything different about a Flashcard that has navigation - it
still reads and closes as before. The value of setting it up early is that the links are in place
and reviewed before the Player experience arrives, at which point every configured Flashcard starts
using its destination with no further work from you.

Because of this, treat navigation as **"prepare now, live later"**: it is safe to add to a live
Project, and it does not disturb Players or change completion, points, or unlocking behaviour.

Two further points about how destinations behave for Players (in force as soon as Player support
ships, and worth knowing now):

- **Availability is checked at the moment a Player loads the Flashcard.** If the destination has been
  deleted, unpublished, or moved to another Project, it is simply not offered to that Player. A
  Player never lands on a broken or empty destination.
- **Players only ever see destinations they are allowed to reach.** For example a private Topic the
  Player has not joined, or a Challenge not assigned to them under a Challenge Pool, is filtered out
  rather than shown. Your Project's existing access rules decide this - navigation adds no
  exceptions to them.

> **[Screenshot placeholder]** - once Player support ships: a Flashcard in the Player app
> showing its navigation button and destination.

---

## Part 5 - Duplication, export and import

### Duplicating

Flashcard Navigation travels with the content you copy, and is re-pointed at the matching new
copies - the same way Map hotspots behave.

| You duplicate | What happens to a Flashcard's navigation |
| --- | --- |
| A **Project** | Carried across and re-linked to the **new copies** of the Topics, Challenges, and Categories it pointed to. Built-in screens and URLs carry over unchanged. |
| A **Topic** | Destinations inside that Topic are re-linked to its new copies. Links to content outside the duplicated Topic are dropped (Topic duplication does not copy other Topics). |
| A **Flashcard / Challenge**, into the same Project | Kept. A link pointing at the Flashcard itself follows the copy. Links to other Project content are kept where they are still valid. |
| A **Flashcard / Challenge**, into a different Project | Links to content (Topics, Challenges, Categories) are **dropped** - that content does not exist in the destination Project, and keeping the reference could point at an unrelated item. Built-in screens and URLs carry over after being checked against the destination. |

A Flashcard with no navigation duplicates exactly as before; no empty navigation setting is created
for it.

### Export and import (project files)

**Export** - a Project or Topic file records each Flashcard's navigation destination alongside the
rest of the Content's settings. Flashcards without navigation are unaffected, so files you exported
before this feature still import exactly as they always did.

**Import** - destinations are re-linked to the newly created Topics, Challenges, and Categories in
the destination Project, then checked against it. Because references are resolved from the file's
own contents rather than assumed to be valid, an imported file can never end up pointing at someone
else's content.

**When a destination cannot be resolved** - for example it referred to content that is not in the
file, or the type of link isn't supported - the import does **not** fail. That one link is skipped,
the rest of the content imports normally, and the import report shows a warning identifying the
affected Flashcard by its ID. Find that Flashcard in the Content list and set its destination
again if you still want it.

**Limitations to expect:**

- Topic files can only be imported into an existing Project (as with all Topic files) - see the
  import/export guide.
- Scale Challenges and API Challenges are skipped on import for an unrelated reason (they are not
  supported in files at all), so Flashcards linking to them will not resolve. Recreate those links
  manually.
- Importing the same file twice into the same Project creates a second set of content with its own
  navigation, not an update of the first.

> **[Screenshot placeholder]** - import result screen showing a Flashcard navigation warning line.

---

## Part 6 - Important considerations

- **Optional.** Navigation is never required. A Flashcard without it behaves exactly as it always
  has.
- **One destination only.** There is no list of links and no way to add a second. Pick the single
  most useful next step.
- **Project-bound.** Only content belonging to the same Project can be selected as a destination.
  There is no way to link a Flashcard to another Project's Topic or Challenge, and saved
  destinations are re-checked against the Project when content is duplicated or imported.
- **Destinations are not locked in place by the link.** Navigation does not unlock anything, does
  not award points, and does not bypass publishing, unlocking rules, or Challenge Pool assignments.
  It only moves the Player somewhere.
- **Unpublished destinations are allowed** (marked with a red dot) so you can build ahead of a
  launch. They are hidden from Players until they become available.
- **Deleting a destination's target does not delete the link** - the target simply stops being
  offered to Players. Clear the navigation yourself if you want the Flashcard to look clean in the
  admin console.
- **Flashcards only.** The Navigation section appears on the Flashcard form, not on Challenge forms
  (Quiz, Video, QR, Form, and the rest). Those content types use their own existing mechanisms.
- **URL discipline.** Use full addresses (`https://`, `http://`, or `www.` - the field also
  accepts `http://`, but prefer `https://`). Other kinds of link (file shares,
  app schemes, scripts) are rejected, as are addresses longer than 500 characters.
- **No reporting yet.** There is no analytics on how often a navigation destination is used.
- **Maps are the alternative** when you want several visual entry points in one place: a Map can
  carry many hotspots with the same destination types, while a Flashcard carries a single one.

---

## Troubleshooting

**I don't see the Navigation section.** Confirm you are on a **Flashcard** form (not a Challenge)
and that you have Owner or Administrator rights on the Project.

**The dropdown doesn't list what I want.** Check that the item is in the same Project and is not
deleted. For **Challenge**, Challenges are grouped by their owning Topic, so expand the right group.

**My saved destination shows in red.** It is unpublished - Players will not be offered it until you
publish it.

**The dropdown shows a destination I deleted.** Refresh the Flashcard edit page; the lists are built
when the page opens. The destination is still filtered out for Players immediately.

**A warning appeared after importing.** It identifies the Flashcard by its ID. Open that Flashcard
(look it up in the Content list), set the destination again, and save. Everything else imported
normally.

**I duplicated a Flashcard into another Project and lost its link.** Expected - see
*Duplication* above. Re-point the copy at content in its new Project.

---

## Related documentation

- [Duplicating Projects, Topics, and Content](./duplicate.md) - how navigation travels with
  duplicated content.
- [Importing and exporting Project files](../import-export/project-files.md) - how navigation
  behaves across a file round trip.

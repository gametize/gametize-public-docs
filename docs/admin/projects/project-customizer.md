---
title: Project Customizer
description: Choose the menu buttons players see, and set the background images for your project's home and topic list.
audience: admin
section: projects
---

# Project Customizer

## Overview

The **Project Customizer** controls how your **Project** looks and feels to players in the
mobile apps and on the web. Two things live here:

- **Menu buttons** - the list of shortcuts players see when they open the project menu,
  including the buttons you add yourself (a topic, a web page, the QR scanner, and more).
- **Backgrounds** - the image behind the Project information screen, and behind the
  **Topic** list.

Changes only affect how the Project appears to players. They do not change points,
content, or who can join.

## Who Can Use This

Project Owners and Project Administrators. The **Project Customizer** entry in
**Project Tools** is hidden from Moderators and User Managers.

## What You Need First

- A Project. You can customise it before or after publishing; players only see the
  result once they can access the Project.
- For the **Teams** and **Community** menu buttons, those features must first be enabled
  in **Project Settings** (the Customizer links you to the right switch if they are not).

## Open the Project Customizer

1. From your dashboard, open the Project (**Manage Project**).
2. In **Project Tools**, under **General**, select **Project Customizer**.

The page shows a **Project Background** section, the **Project Menu Buttons** section, a
**Preview** of the player screens, and **Save** controls (a sticky **Save** button at the
top and **Save Changes** below each section). The save buttons activate once you have
made a change, and "Your updates are saved." confirms when the page saves.

## Choosing the Menu Buttons

Players open the menu from the menu icon at the bottom-right of the screen, on both
mobile and web. This is what your menu shows:

These buttons will appear when your players tap/click on the Menu icon. A new Project
starts with the default set: **Teams**, **Activity**, **Leaderboard**, **Rewards**,
**Bookmarks**, and **Community**.

### Show or hide the Teams and Community buttons

The **Teams Button** and **Community Button** each have a **Show Button** /
**Hide Button** toggle near the top of the section. Each is only available when the
matching feature is enabled for the Project - if not, select the **Enable?** link shown
there, which opens the right setting in **Project Settings**.

### Add a new button

1. Select **Add Button**. A new button row appears in the list, and in the editor below
   it. (If you already have the maximum of 8 buttons, a warning appears instead - remove
   one first.)
2. Choose a **Type**. Alongside the default screens (which you can re-add if removed),
   the types you can add include:

| Type | What players get |
| --- | --- |
| **Topic** | Opens one specific Topic. |
| **Topic Category** | Opens the list of Topics in one category. |
| **Challenge/Flashcard** | Opens one specific Challenge or Flashcard. |
| **Players** | Opens the list of players in the Project. |
| **Hyperlink** | Opens a web page in a browser or new tab/window (enter a URL starting with `https://`). |
| **QR Scanner** | Opens the QR scanner, for scanning QR codes tied to activities. (Mobile apps only - it is not usable on the web.) |
| **Achievements** | Opens the player's achievements list. |
| **Calendar** | Opens the Project calendar view. |
| **Support** | Opens the Project's support email so players can contact you. |

3. Give the button whatever content it needs:
   - **Topic**, **Topic Category**, **Challenge/Flashcard**: select **Select ...** to
     choose the item from a popup. The item must be published for the link to work for
     players.
   - **Hyperlink**: enter the web address (it must start with `https://`).
   - **Support**: the button uses the Project's **Contact Email** from Project Settings -
     the row shows the current address with an **edit** link.
   - The other types open product screens directly and need no extra setting.
4. Rename the button if you like - select the pencil icon and type a new label (up to 25
   characters). Each button in the menu must have a different name; saving with a
   duplicate name shows "Please enter a unique button name."

You can add and edit several buttons before saving.

### Reorder and remove buttons

- **Reorder**: select **Reorder**, then drag buttons up or down using the handle, and
  select **Finished** - the preview refreshes. Your order is the order players see.
- **Remove**: select the trash icon on a button's row. The button leaves your custom menu
  (the underlying feature is not switched off anywhere else).

### Keep the menu short

The preview beside the editor shows the player's **Home View** and **Expanded Menu**. It
warns that the actual look varies by device, and recommends keeping a small number of
menu buttons - on lower-resolution screens, a full 8-button menu may not display
comfortably.

## Other Settings

- **Enable content search for my Project** - a checkbox that shows a search bar so
  players can find content in your Project. It is marked as deprecated: newer apps
  always have search on, and the option will be removed later.

## Set Background Images

The **Project Background** area on the Customizer page is the quick entry. Select
**More Background Settings** to open the **Project Customizer: Backgrounds** page, which
covers both images:

- **Project Background** - appears as part of your Project information screen (the
  player's landing view). Portrait-oriented image.
- **Topic List Background** - appears behind the list of Topics. Square-oriented image.

For each, select the image slot to **Change** it: upload a new image or pick one you have
uploaded before, and you can remove the current image.

The same image is shown cropped two ways - "This background image will appear
center-cropped in **portrait orientation on mobile devices**, and **landscape
orientation on desktop screens**." Design your image so the key parts survive both crops.
The page links a support article with recommended background image specifications.

> **[Screenshot placeholder]** - the Backgrounds page showing the Project Background and
> Topic List Background slots.

Individual Topics and content screens can also have their own custom backgrounds, set on
those items. Those are separate from this page but are cleared by the full reset below.

When you are done, select **Save** (or **Save Changes**) - "Your updates are saved."
confirms.

## Resetting

Two resets exist, both asking you to confirm:

- **Reset to Default** (in the menu buttons area) - removes your custom buttons and
  restores the default menu. Custom buttons only; backgrounds are untouched. The popup
  warns: "You are resetting all custom buttons back to default. This action cannot be
  undone."
- **Reset customization to default** (top of the page, under "Made a mistake? Discard all
  your changes and revert back to the default look.") - reverts **menu buttons** and
  **all background settings**, including custom backgrounds for all Topics in the
  Project. This also cannot be undone.

## Things to Know

- **Menu buttons are limited to 8** in total, including the defaults you keep.
- **Button names must be unique** within the menu, and are limited to 25 characters.
- **Linked content must be published** - a button pointing at an unpublished Topic,
  category, or Challenge will not resolve for players.
- **Nothing here deletes content.** Hiding a button only removes the shortcut; disabling
  Teams or Community in Project Settings is a different action.
- The **Preview** is illustrative - the exact layout depends on the player's device and
  resolution. Test on a real device after big changes.
- Player-side support: the menu, backgrounds, and button destinations work in the mobile
  apps and the Player web app. The **QR Scanner** button opens the scanner in the mobile
  apps only.

## Related documentation

- [Publish and privacy](./publish-and-privacy.md) - publish the content your buttons
  point at.
- [Project settings](./project-settings.md) - enable Teams and Community, and set the
  support email used by the **Support** button.
- [Project Tools overview](./project-tools.md) - where the Customizer sits among the
  per-project tools.
- [File Manager](../import-export/file-manager.md) - reuse the same images and get
  embed links for videos on Enterprise platforms.

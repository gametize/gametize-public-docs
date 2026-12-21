---
title: Pop-up Alerts
description: Show players a pop-up with an image or an embedded web page when they enter your Project, and remove it when it is no longer needed.
audience: admin
section: projects
---

# Pop-up Alerts

## Overview

A **pop-up alert** is a full-screen message players see when they open your **Project**. Use
it to announce a change, highlight a campaign, or send players to a specific page. The alert
stays in place until you remove it, so it is best for something timely that you remember to
clear.

An alert is either an **image** you upload, optionally linked to a web page, or an
**embedded website**. Each Project can have one pop-up alert at a time.

## Who can use this

The **Project Owner** and **Project Administrators**. Moderators and User Managers do not see
the **Pop-up Alert** tool.

## What you need first

- A Project you own or administer.
- For an image alert: a **JPG, PNG, or GIF** file (kept under 1.5 MB). See the recommended
  image specifications linked on the form.
- For a website alert: the page's address. It must start with `https://`.

## Create a pop-up alert

1. Open the Project and go to **Project Tools** > **General** > **Pop-up Alert**.
2. Under **Create an Alert**, choose an **Alert Type**:
   - **Image** - shows the image you upload.
   - **Website** - embeds a web page inside the alert.
3. Enter a **Title** (up to 25 characters). This is the heading shown across the top of the
   alert.
4. Add the content:
   - For **Image**, select **Upload an Alert** and choose your image. Optionally enter a
     **URL to Open when Alert is Clicked/Tapped** so players are taken somewhere when they
     tap the alert.
   - For **Website**, enter the **URL to Embed**. You are still asked to upload an image - it
     is shown to players on older app versions that cannot display an embedded page.
5. Watch the **preview** on the left to check how the alert will look.
6. Select **Create Project Alert**.

You see the message "Your alert has been created!" and the page switches to show the alert
under **Your Current Alert**. The pop-up is live for players as soon as you create it - there
is no separate publish step.

## Replace a pop-up alert

A Project holds one alert at a time, and the create form only appears when no alert is set.
To replace an alert, remove the current one first:

1. On the **Pop-up Alert** screen, under **Remove Current Alert?**, select **Remove Alert**
   and confirm. You see "Your alert has been removed!" and the create form reappears.
2. Follow the steps under [Create a pop-up alert](#create-a-pop-up-alert) to add the
   replacement.

## Remove a pop-up alert

1. Open **Project Tools** > **General** > **Pop-up Alert**.
2. Under **Remove Current Alert?**, select **Remove Alert**.
3. Confirm. The alert no longer appears for players entering your Project.

The page notes what the alert does when removed:

> This alert will no longer appear when Players enter your Project.

## Things to know

- **One alert per Project.** Creating a new alert replaces the current one.
- **Website alerts need a secure address.** Only `https://` pages can be embedded.
- **Upload an image even for a website alert.** It keeps the alert working for players on
  older app versions.
- **Image rules.** JPG, PNG, or GIF only, and under 1.5 MB. The form links to the recommended
  alert image specifications.
- **It shows on every entry.** The alert appears each time players open the Project - in the
  mobile apps and on Player web - including players browsing a public Project before signing in.
- **Remember to clear it.** An alert keeps showing until you remove it - retire it once the
  announcement is no longer current.

## Troubleshooting

| Problem | Cause and fix |
| --- | --- |
| **Create Project Alert** does nothing on Website type | The **URL to Embed** is missing or not an `https://` address. Enter a secure URL. |
| Image upload rejected | The file is not JPG, PNG, or GIF, or is over 1.5 MB. Re-check the file and try again. |
| Title not accepted | The **Title** is empty or longer than 25 characters. |

## Related documentation

- [Your Project Home Screen](./project-home.md) - the Project's landing page in the admin
  console.
- [Project Tools overview](./project-tools.md) - where the **Pop-up Alert** tool sits.
- [Announcements](./announcements.md) - a short pinned note instead of a full-screen pop-up.

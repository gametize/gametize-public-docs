---
title: Embed Code and API Access
description: Embed your project as an iframe on your own website, and find the project's API secret key on Enterprise platforms.
audience: admin
section: projects
---

# Embed Code and API Access

## Overview

Every **Project** has a player web app that can run inside your own website, and - on
Enterprise platforms - a per-project **secret key** that lets your systems talk to the
Gametize API for that Project. This guide explains the **Project Embed Code** surface:
what the embed code is, where you find it, and what the API key is for.

For the API itself - authentication, endpoints, and the published reference - see the
[Administrator API documentation](../../api/index.md) (Beta).

## Who Can Use This

Owners and Project Administrators. The embed code is also visible to anyone who can open
the **Share** popup on a published Project.

## Embedding the Project on Your Website

Embedding shows the Project's player web app inside a page on your own site, in an
iframe. Players who reach the embedded page join and play exactly as they would on the
direct link.

There are two ways to get the embed code:

### From the share popup (both platforms)

1. Open a **published** Project's home screen and select **Share**.
2. Under **Embed your Project**, copy the iframe code from the box.
3. Paste it into your website where you want the Project to appear.

### From the Project Embed Code page (Gametize.com)

On Gametize.com, the **Project Embed Code** page shows the iframe embed code for the
Project, plus a separate set of steps for adding the Project as a tab on a Facebook page.

> **Availability:** the dedicated embed page is not currently reachable from the admin
> console's navigation. Use the **Embed your Project** box in the **Share** popup, which
> gives you the same embed. If you were directed to the embed page by support, ask them
> for the current link.

The embed loads the Project in a fixed-size frame (the Share popup box uses width 1024,
height 562 by default). You can adjust the `width` and `height` values in the copied code
to suit your page layout - the Project scrolls inside the frame.

**Embedding needs the web app.** If your platform has no player web application, the
page or popup notes "A default web application is not configured." and there is nothing
to embed - the mobile apps and the Project Code still work.

## Your Project's API Secret Key (Enterprise Platforms)

> **Gametize.com:** the API details page is not currently exposed in the Gametize.com
> admin console. Use the [Administrator API documentation](../../api/index.md) to get
> started, and contact support if you need your Project's key.

Each Project on an **Enterprise platform** has its own **secret key**:

- It **uniquely identifies your app** and grants it access to all content in that
  Project.
- It is **Project-specific** - a key for one Project only ever reads or acts on that
  Project's data.

### Where to find it

- **On your dashboard:** the card for each Project you own or administer shows an
  **API Key** row, with a short explainer beside it.
- **On the Project's API details page** (titled "Embed Code + Project API Details"):
  the **Your Unique Secret Key** box. Like the embed page, this page is not currently
  linked from the console's navigation - the card row is the practical place to read it,
  and support can point you to the page when needed.
- **Inside the API guide:** when a Custom Behaviour Challenge is set up in a Project, its
  API guide page notes that a secret key "has been automatically generated" for the
  Project and links to where you retrieve it.

### What it is for

The key is how the Gametize API recognises that a request belongs to your Project - for
example, awarding players for **Custom Behaviour** challenges from your own website or
app ("Complete this Challenge via the API"). Every Challenge has a unique identifier you
pass along with the key.

Treat the key as a credential:

- Do not publish it on public pages or embed it in client-side code where anyone can
  read it.
- The key grants access to **one** Project only, which limits the blast radius if it
  leaks.
- Anyone who can see the key can act through the API as your Project.

## Things to Know

- **Publish before embedding or sharing.** Unpublished Projects refuse access - the
  iframe and links show nothing playable to players.
- **The embed is the live web app.** Changes you make to the Project (topics, rewards,
  settings) appear in the embedded view as they do anywhere else.
- **One key per Project, auto-generated.** There is no separate request step.
- **Player accounts still apply inside an embed.** Players sign in, join, or enter as
  guests according to the Project's [privacy and sign-in settings](./publish-and-privacy.md).

## Related documentation

- [Your project home screen](./project-home.md) - the Share popup and its embed box.
- [Project cards on your dashboard](../dashboard/project-cards.md) - the API Key row on
  Enterprise project cards.
- [Publish and privacy](./publish-and-privacy.md) - publishing, and who can join once
  they reach the embed.
- [Administrator API documentation](../../api/index.md) - the full API reference
  (Beta).

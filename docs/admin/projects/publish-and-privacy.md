---
title: Publish and unpublish a project
description: Make your project live for players, take it offline, and control who can join with privacy and guest sign-in.
audience: admin
section: projects
---

# Publish and unpublish a project

## Overview

Creating a project does not make it live. **Publishing** releases the project to players;
**unpublishing** hides it again until you are ready. Publishing works together with the
project's **privacy** setting, which decides *who* can join once the project is live:
anyone (**public**) or only invited players (**private**).

Two more layers exist inside a published project: players can only see content
(**Topics**, **Challenges**) that is itself published. Publishing a project opens the door;
publishing content decides what players find behind it.

## Who can do this

Only the project **owner** and **Project Administrators** can publish or unpublish. On
unauthorised roles the status bar notes: "Only Administrators can publish this Project."

## Publish a project

From either place:

- **Dashboard card:** select **Publish** on the project's card.
- **Project Settings:** select **Publish** in the sticky buttons at the top-right.

Confirm the prompt - "You are publishing this project. The project will now be live for your
players to access." - and the action completes with a success message ("Published
successfully."). A project with no content yet warns you first ("You do not have any content
in this project yet.") but can still be published.

Publishing a project does not publish its content on its own - each Topic and Challenge keeps
its own published state.

## Unpublish a project

Select **Unpublish** in the same places and confirm - "You are unpublishing this project. The
project will now be hidden from players." Unpublishing hides the project from players in every
application: it disappears from their project lists, and the web and app entry points no
longer open it. Nothing is deleted - players who try to visit see a not-available message.
Republish any time; all content, players, points, and history are preserved.

### The unpublished warning bar

While a project is unpublished, every admin screen inside it shows a red bar:

> **This Project is not published yet.**
> You must publish your project in order for your content to be visible. [**Publish your
> Project now**]

It disappears as soon as the project is published.

> **[Screenshot placeholder]** - the red not-published status bar at the top of the Topic Manager.

## Set project privacy

Privacy is the **Public Project** / **Private Project** choice on the creation form
(Gametize-powered platforms) and in [Project Settings](./project-settings.md) everywhere.

| | Public project | Private project |
| --- | --- | --- |
| Who can participate | Anyone who finds the project code or link | Only players you invite or add |
| Discoverability | Listed where players browse projects | Hidden from public listings |
| Typical use | Open communities, customer programmes | Employee, classroom, or client-only projects |

The form carries a standing caution: you are **not recommended** to change privacy after
launch, because players' access changes the moment you save.

> **Gametize.com:** projects you create start **private**, even though the creation form does
> not ask - this prevents a half-built project from being discovered or consuming public
> usage. Open [Project Settings](./project-settings.md) and select **Public Project** when
> you are ready to launch.

### Guest sign-in (public projects, web)

For a **public** project, **Project Settings** offers **Public Projects Only: Show Guest
Sign-in (Optional)**. Enable **Allow guests to participate without registering for an
account** and a guest option appears on the project's player sign-in screen, so players can
try the experience without creating an account.

- Guest sign-in is available only on web platforms - the option says so.
- The option only appears where guest sign-in is supported on your platform. If it shows
  "This feature is not enabled for this platform.", it is not available on your plan or
  installation.

## Things to know

- **Publish order:** publish the project first, then the Topics and Challenges you want
  visible. Unpublishing a project hides everything inside it regardless of their own status.
- **Scheduled content still applies:** Topics and Challenges can carry their own schedules;
  project publishing gates the whole set.
- **Points and history survive unpublishing.** Taking a project offline does not remove
  players, completions, or leaderboard data.
- **Private projects need invitations.** Use the **Player Manager** to invite or add players
  before launch. See the players guides for each invitation method.

## Troubleshooting

**Players can't find my published project.**
Check the project is published (green **Published** tag on the card), its privacy is
**Public Project** if you expect open joining, and you shared the correct web address or
Project Code.

**The Publish button does nothing.**
You may not have admin rights on this project, or another user has the page open - reload
and check the role tag on the dashboard card.

## Related documentation

- [Create a project](./create-a-project.md)
- [Project settings](./project-settings.md)
- [Your project home screen](./project-home.md) - the Share popup players' links come from.
- [Reset or delete a project](./reset-and-delete.md)
- [Organise projects on your dashboard](../dashboard/organise-projects.md)

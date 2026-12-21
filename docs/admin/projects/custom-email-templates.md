---
title: Custom Email Templates
description: Rewrite the subject and body of the project emails players receive - invitations, redemption confirmations, notifications, and more - for one project.
audience: admin
section: projects
---

# Custom Email Templates

## Overview

Gametize sends several automatic emails to players on your Project's behalf - join
invitations, reward redemption confirmations, in-project notification emails, and more. Each
one starts from a standard template. **Custom Email Templates** lets you rewrite the subject
line and body of those emails for one Project, so they carry your tone and branding.

Changes apply only to this Project and only to players of this Project.

## Who can use this

The **Project Owner** and **Project Administrators**.

**Gametize.com:** customising email templates is a paid-plan feature. On a plan without it, the
editor opens with an upgrade prompt covering the form, and saving is blocked.

## What you need first

- A Project you own or administer.
- The wording you want players to receive. Email bodies are HTML, so plain text works, and
  you can add basic formatting and images.

## Which emails you can customise

Open **Project Tools** > **General** > **Custom Email Templates** to see the list of
**Available Email Templates**. The templates offered are the project-scoped ones, typically:

- **Reward Redemption Email** - confirms a player's redemption.
- **Email Invitation to Project (For Existing Users)** and **(For New Users)** - sent when you
  invite players.
- **Email Invitation to Topic** - sent when a player is invited into a Topic.
- **In-Project Notification Email** - the email copy of an in-project notification.
- **Refer a Player to the Project** and **Refer a Player to a Challenge** - invites that
  players send to friends.
- **Digital Certificate Issuance** - sent when a certificate is issued, where certificates
  are available.
- **Login Verification Code** - the sign-in code email. Some platforms list language variants
  of this one (for example Spanish, German, or Portuguese); customise each variant that
  appears if you want them all rewritten.

The exact list depends on your platform's configuration.

## Customise a template

1. On the **Email Templates** list, select **Edit Template** on the row of the email you want
   to change. The **Customize Email Template** page opens, titled with the template's name.
2. Enter the **Email Subject**.
3. Write the **Email Body** in the **Code** tab. Use the tags listed under **Email Template
   Tags** (such as `[RECIPIENTNAME]` or `[PROJECTNAME]`) as placeholders - each is replaced
   with the real value when the email is sent. The tags available depend on the template.
4. Select the **Preview** tab to see the email as players will receive it.
5. Select **Save Changes**. You see "Your updates are saved." and return to the template list.

The next email of that type sent to your players uses your version.

## Revert a template to the default

Once you have saved a custom version, the editor offers a reset:

> **Made a mistake?** Discard all your changes and revert back to the default template.

Select **Reset to default template** and confirm. The confirm warns:

> This email template will be reset to our platform defaults and ALL changes you've made to
> this template will be discarded.

The editor then shows the default content again, and future emails use it.

## Things to know

- **Per project.** Customising a template changes it only for this Project; other Projects
  keep their own versions or the defaults.
- **HTML only, with guardrails.** The body is HTML. Scripting and `iframe` embeds are
  rejected - the save fails and you can correct and retry.
- **Foreign characters and symbols** are not fully supported in email bodies. The page
  recommends encoding them as HTML entities with an HTML encoder.
- **Links in the body:**
  **Gametize.com:** links are restricted to an approved list of widely used sites (Gametize
  and other major platforms). Projects on the VIP plan can include custom URLs; the editor
  shows a privilege note when your Project qualifies.
- **Never include secrets.** The template content is edited by everyone with project admin
  access - keep credentials and private data out of it.

## Troubleshooting

| Problem | Cause and fix |
| --- | --- |
| Save is refused | The subject or body is empty, or the body contains disallowed code (for example an `iframe`). Correct it and save again. |
| A tag shows literally, like `[ITEMPRICE]` | Tags only fill in for the template they belong to. Check the **Email Template Tags** list on the page for what this template supports. |
| Emails still arrive in the old wording | You edited a different template (for example the *existing user* invitation when your players are new and get the *new user* version), or the change was reset. |

## Related documentation

- [Project Tools overview](./project-tools.md) - where the tool lives.
- [Reward Manager](../rewards/manage-rewards.md) - what triggers the redemption email.
- [Spreadsheet bulk imports](../import-export/spreadsheet-bulk-imports.md) - inviting many
  players at once, which sends your customised invitation.

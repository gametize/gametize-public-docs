---
title: Reward Manager: browse, create, and manage rewards
description: Browse your rewards in the Reward Manager, and create, edit, publish, and delete them, including collection, cancellation, and admin-only settings.
audience: admin
section: rewards
---

# Reward Manager: browse, create, and manage rewards

## Overview

The **Reward Manager** is where you build and look after the Rewards in your Project.
A Reward is something Players spend their **Points** to redeem - a voucher, a physical
item, a privilege, or anything else you choose to offer.

This guide covers the core Reward workflow in the admin console:

- browsing, searching, and filtering the reward list,
- creating, editing, publishing, and deleting Rewards,
- the per-Reward fulfilment settings: **Require collection**, **Allow cancellation**, and
  **Limit redemptions to Admins**.

For restricting a Reward to a chosen list of Players, see
[Private Rewards and the Reward Player Manager](./private-rewards.md).

> **Availability:** the Reward Manager is part of the admin console and is available on
> Gametize.com and Enterprise platforms. Rewards appear in the Player apps (mobile and
> web) in your Project's Rewards store.

---

## Who can use this

- **Project owners and administrators** can do everything in this guide: view the list,
  create and edit Rewards, publish and unpublish, and delete.
- **Moderators** can open the Reward Manager, search and filter the list, and use the
  operational actions on each row - **Redeem for Players**, **Redemption History**, and
  the **Players Manager** for private Rewards. Moderators cannot create, edit, publish,
  or delete Rewards.
- The **User Manager** role does not have access to the Reward Manager.

If a button described here is missing for you, check your role on the Project.

---

## What you need first

- Access to your Project's admin console as an owner or administrator (for authoring).
- A clear idea of each Reward's **Points** price and how Players receive it - digital
  hand-over, in-person collection, or admin-issued.
- A square image for each Reward - an image is required when you create a Reward.

---

## Part 1 - Browsing the Reward Manager

### Opening the Reward Manager

Open **Project Tools** (the wrench button on the right edge of your Project's screens) and
select the **Reward Manager** tile. The page is titled **Reward Manager**, with the context
line **For Project: <your project>**. Beneath the title you will see:

- a **New Reward** button (top right),
- a row of **Bulk Actions** links, including **Reorder Rewards**,
- a category filter (**All Categories**) and a **Manage Reward Categories** button,
- a search box with the placeholder **"Search by keyword/phrase"**,
- the rewards table.

> **[Screenshot placeholder]** - the Reward Manager list page with the header, Bulk
> Actions, category filter, search bar, and several reward rows.

### What each row shows

Each Reward is one row under two headings, **Reward** and **Price & Quantity**, plus an
**Actions** column:

| Information | Meaning |
| --- | --- |
| Image and name | The Reward's picture and **Reward Name**. |
| Reward ID | The Reward's numeric ID, shown as a tag under the name. |
| Published / Not published | A green or red dot and the publication state. See Part 3. |
| Public / Private | The Reward's visibility setting. See
[Private Rewards](./private-rewards.md). |
| Categories | The **Categories:** line lists the Reward's category tags, or **None**. |
| Type hint | "This reward has several options." or "This reward has voucher codes" for
special Reward types. |
| Points | The price a Player pays to redeem the Reward. |
| Redeemed | How many times the Reward has been redeemed. |
| Remaining / Total | Stock left and total stock. **Unlimited** when you set no total. |

### Searching and filtering

- **Search:** enter text in the **"Search by keyword/phrase"** box - the list narrows to
  Rewards whose name or description matches. Use **Clear** to reset.
- **Filter by category:** choose a category from the **All Categories** dropdown to see
  only Rewards in that category. Manage the category list with **Manage Reward
  Categories**.
- When more results exist than fit on the page, select **See more items!** below the
  table to load the next page.

Empty results are labelled clearly:

- "There are no rewards for this Project yet." (nothing created),
- "There are no rewards for this category yet." (filter with no matches),
- "There are no rewards matching your search keyword/phrase." (search with no matches).

### Row actions at a glance

Depending on your role, the Reward type, and remaining stock, each row can offer:

| Action | Who sees it | What it does |
| --- | --- | --- |
| **Edit Reward** | Owners and administrators | Open the edit form. |
| **Players Manager (N)** | Owners, administrators, moderators | Assigned-Players page for a private Reward; N is the count. |
| **Voucher Codes** | Owners and administrators | Codes page for a voucher-code Reward. |
| **Redeem for Players** | Owners, administrators, moderators | Grant this Reward to one or many Players from the admin console. Hidden when the Reward is sold out. |
| **Redemption History** | Owners, administrators, moderators | Per-Reward list of redemptions, with collect and cancel actions. |
| **Publish** / **Unpublish** | Owners and administrators | Change the Reward's publication state. |
| **Delete** | Owners and administrators | Permanently remove the Reward. |

> **Gametize.com:** the **Download Report** button in the Reward Manager header
> (project-level reward redemptions) is only shown when your plan includes report
> downloads.

---

## Part 2 - Creating a Reward

### 1. Open the form

In the Reward Manager, select **New Reward**. The page is titled **New Reward**.

### 2. Fill in the essentials

| Field | Notes |
| --- | --- |
| **Reward Image** | Required. Select the image tile and choose **Change** to upload or pick an image. |
| **Reward Name** | Required, up to 100 characters. Players see this in the Rewards store. |
| **Reward Description** | Required, up to 10,000 characters. Include the essentials for redeeming: where, when, and any conditions. |
| **Reward Category** | Optional. Choose one category, or **No category**. Create categories first with **Manage Reward Categories**. |
| **Price (in points)** | Required. "This number of points will be deducted from the player to redeem this reward." |

> **[Screenshot placeholder]** - the top of the New Reward form: image tile, Reward
> Name, Reward Description, Reward Category, and the Price field.

### 3. Add optional description stages

Under **Reward Description**, expand **Additional Reward Description Types (Optional)**.
A Reward can carry three description parts, and the player apps append them at the right
moment:

1. The main description (always visible).
2. **"Additional description to show after Reward is redeemed"** - appears once the
   Player has redeemed the Reward.
3. **"Additional description to show after Reward is collected"** - appears once the
   Reward has been collected.

Use these for hand-over instructions that only make sense after the points are spent -
for example, where to show the screen, or a thank-you line for after collection.

### 4. Set the fulfilment options (Basic Settings)

The **Basic Settings** box holds the price and the three settings explained in Part 4:

- **Require collection** - "This reward must be manually collected."
- **Allow cancellation** - before collection only (default), or any time.
- **Limit redemptions to Admins** - "Only admins may redeem the reward on behalf of
  players."

Plus **Reward Visibility** (**Public** or **Private**) - covered in
[Private Rewards and the Reward Player Manager](./private-rewards.md).

### 5. Set stock and per-Player limits (Reward Limits, optional)

Under **Advanced Settings**, the **Reward Limits (Optional)** section holds:

- **Total available** - how many copies exist. Leave it blank for unlimited quantity.
  Once a Reward has options or voucher codes, its stock is managed per option or by the
  code count instead, and this field is locked.
- **Redemption limit per player** - how many times one Player may redeem, over a chosen
  window: **All Time**, **Daily**, **Weekly**, **Monthly**, or **Yearly**. Leave it
  blank for no per-Player limit.

If your Project has an overall redemption limit set in **Reward Settings**, the form
reminds you that the project-wide limit overrides the per-Reward limits set here.

### 6. (Optional) Enable reward options or voucher codes

**Enhanced Reward Options (Optional)** lets you change the Reward from a single item to
one of two special types:

- **Enable reward options** - the Reward has variants (such as size, colour, or type)
  that Players select when they redeem, each with its own quantity.
- **Enable voucher codes** - the Reward draws from a pool of unique codes that you
  upload after the Reward is created.

Both types are **fixed once the Reward is saved** - the option cannot be switched off
later, and a Reward cannot be both types. If you enable voucher codes, the form takes
you to the voucher-code upload page immediately after creating the Reward.

### 7. (Optional) Lock the Reward

**Lock this Reward? (Optional)** attaches an unlocking rule: the Reward shows a locked
icon in the store until a Player meets your requirement (for example, completing certain
content). Players can still see that the Reward exists, but cannot redeem it until the
rule is satisfied.

### 8. Create and publish

Select **Create Reward**. The Reward Manager opens with the confirmation "Your Reward has
been created!" - and the new Reward is listed as **Not published**.

**New Rewards always start unpublished.** Players cannot see or redeem an unpublished
Reward. When you are ready, select **Publish** on the Reward's row; the confirmation is
"Published successfully."

---

## Part 3 - Publishing and unpublishing

Publication is a single switch per Reward, available to owners and administrators from
the row actions:

- **Publish** makes the Reward visible in the Rewards store to everyone entitled to see
  it (all Players if public; only assigned Players if private).
- **Unpublish** hides the Reward completely - "This will hide this reward such that no
  one will see it. You may republish at any time." Players cannot start new redemptions
  while it is unpublished.

Unpublishing is reversible and keeps everything intact: the Reward's stock counts, its
redemption history, and Players' existing redemptions (including pending collections)
are unchanged. Use unpublish to pause a Reward; use **Delete** only to remove one.

Toasts confirm each change: "Published successfully." and "Unpublished successfully."

---

## Part 4 - Fulfilment settings: collection, cancellation, admin-only

These three settings in **Basic Settings** control what happens around the redemption
itself. They can be changed later from **Edit Reward**.

### Require collection

> Checkbox: **"This reward must be manually collected."** - enabled by default for new
> Rewards.

- **When enabled**, a Player redeems the Reward with their Points, and the Reward then
  waits in a pending state until it is **collected**. Use this when handing the Reward
  over involves a person or place - merchandise, a gift card picked up at a counter, a
  reserved spot. The collection step happens on the Player side (for example, showing
  the redemption at the collection point); an administrator can also collect it for the
  Player from the **Redemption History** page.
- **When disabled**, the Reward is automatically marked as collected the moment it is
  redeemed. Use this for Rewards that need no hand-over - digital codes delivered
  through the Reward itself, or benefits you simply record.

Tip: the optional "after redeemed" and "after collected" descriptions (Part 2, step 3)
are the natural place for collection instructions and post-collection messages.

### Allow cancellation

> Dropdown, with two choices:
> - **"Allow cancellation before collection only (default)."**
> - **"Allow cancellation any time."**

This setting governs whether Players can change their mind about a redemption, and for
how long:

| Setting | Player can cancel |
| --- | --- |
| Before collection only (default) | Yes - while the redemption has not been collected yet. |
| Any time | Yes - even after the Reward has been collected. |

A cancelled redemption gives the Player their Points back and restores the Reward's stock
(**Remaining** count increases by one). With the default setting, once
a redemption is collected, only an administrator can cancel it (from **Redemption
History**); the Player's own cancellation is blocked because the Reward "has already been
collected".

Choose **any time** for Rewards where a hand-over genuinely can be undone (for example,
a reusable item returned in original condition). Keep the default for one-way Rewards -
food, drink, vouchers once issued.

### Limit redemptions to Admins

> Checkbox: **"Only admins may redeem the reward on behalf of players."**
> "If left unchecked, anyone in your project may redeem this reward directly."

When enabled, the Reward is hidden from self-service redemption: a Player who tries to
redeem it directly gets an error that redemption is only for administrators. Owners,
administrators, and moderators then grant it from the Reward Manager using **Redeem for
Players** - individually or in bulk.

Use this for Rewards that must be controlled or vetted before anyone receives them:
high-value items, scarce allocations, or anything requiring a judgement call.

This admin-only setting is separate from **visibility**: an admin-restricted Reward can
still be **Public** (everyone sees it, nobody self-redeems) or **Private** (only the
assigned Players even see it). It is also separate from **Lock this Reward?** - a locked
Reward can be redeemed by Players once they meet the rule, while an admin-only Reward
can never be self-redeemed.

---

## Part 5 - Editing a Reward

Select **Edit Reward** on the row. The form opens as **Edit Reward** with every current
value filled in, including the option and voucher-code states (which are locked -
"Reward options enabled" / "Voucher codes enabled").

Make your changes and select **Save Changes**. The form reloads with the confirmation "Your
updates are saved." - use the breadcrumb at the top of the page to return to the Reward
Manager and see the updated row. Edits apply immediately to the store: Players see the new
name, image,
description, and price on their next view.

Things to keep in mind while editing:

- **The price can change after release.** Players who already redeemed paid the old
  price; the new price only affects future redemptions.
- **Stock fields react to the Reward type.** **Total available** is locked for option
  and voucher-code Rewards; per-option quantities are edited in the options section.
- **Changing Reward type is not possible.** Standard stays standard; options or voucher
  code Rewards keep their type. If you chose wrong, create a new Reward.
- If you leave the form with unsaved changes, the console warns you before you go.

---

## Part 6 - Deleting a Reward

Deleting is permanent, so it goes through a dedicated confirmation page.

1. Select **Delete** on the Reward's row (owners and administrators). The **Delete
   Reward** page opens, showing the Reward you are about to remove, and warns you:
   - Players who have redeemed the Reward but have **not collected** it will not be
     able to do so, and their points **will not** be refunded.
   - Players who have **already collected** the Reward keep it.
2. Type **confirm** in the box and select **Proceed**.

The list returns with "Your Reward has been deleted!"

Because uncollected redemptions are lost without refund, prefer **Unpublish** if you
only need to stop a Reward from being redeemed - and handle outstanding collections
first (collect or cancel them in **Redemption History**) if you must delete.

---

## Things to know

- **Publication, visibility, stock, and limits are independent switches.** A published,
  public, unlimited Reward with no lock is the simplest case; any of the others can
  narrow it further. Each one answers a different question: *is it live*, *who can see
  it*, *how many exist*, and *how often can one Player redeem*.
- **Sold-out Rewards drop their admin shortcut.** When a limited Reward's remaining
  count reaches zero, **Redeem for Players** disappears from its row.
- **Reward names and descriptions are Player-facing copy.** Players see exactly what you
  type in the Rewards store and in their redeemed rewards list (**Rewards I've
  Redeemed**).
- **Ordering matters to Players.** Players browse Rewards in the order you arrange -
  use **Bulk Actions -> Reorder Rewards** to put priority Rewards first.
- **Deletion vs history.** Deleting a Reward does not erase what Players already
  collected; but the Reward row and its admin redemption history are removed, so
  download your reward reports first if you need the records.

## Troubleshooting

**Players say they cannot see a Reward that exists.**
Check, in order: is it **Published**? Is it **Private** with the Player unassigned?
Does it have an unlocking rule the Player has not met? Is it sold out (**Remaining: 0**)?

**"You must upload an image for your Reward!" when saving.**
Every Reward needs an image. Select the image tile and upload or choose one before
saving.

**The Total available box is greyed out on an existing Reward.**
The Reward uses options or voucher codes - stock is set per option, or by the number of
codes you upload, instead.

**A Player says they cannot cancel a redemption.**
With the default **Allow cancellation before collection only**, cancellation closes once
the Reward is collected. An owner or administrator can still cancel it from
**Redemption History**.

---

## Related documentation

- [Announcements](../projects/announcements.md) - pin a short note to the top of the
  Rewards section for players to see.
- [Private Rewards and the Reward Player Manager](./private-rewards.md) - restrict a
  Reward to the Players you assign.
- [Duplicate projects, topics, and content](../content/duplicate.md) - what happens to
  Rewards when you copy a Project or Topic.
- [Import and export project files](../import-export/project-files.md) - Rewards in
  portable project files.
- [Data Sync and Data Dump](../analytics/data-sync-and-data-dump.md) - continuous export
  of reward redemption data to your own database. (Beta.)

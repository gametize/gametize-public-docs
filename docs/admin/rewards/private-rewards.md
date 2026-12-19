---
title: Private Rewards and the Reward Player Manager
description: Restrict a reward so only the players you assign can see and redeem it.
audience: admin
section: rewards
---

# Private Rewards and the Reward Player Manager

## Overview

Every **Reward** in the **Reward Manager** has a **visibility** setting: **Public** or
**Private**.

- A **public** Reward is visible to every Player in the Project. This is the default.
- A **private** Reward is visible **only to the Players you assign to it**. Players who are
  not assigned never see it in the Rewards store and cannot redeem it.

Visibility is an independent switch. It does not change the Reward's publication status,
points price, stock, unlocking rule, or redemption limits - it only decides **who can see
it**.

> **Access is not a free pass.** Assigning a Player to a private Reward grants **visibility
> only**. The Player must still satisfy every normal requirement of the Reward: unlock it if
> it has an unlocking rule, pay its points price, and stay within its redemption limits.
> Assignment does not unlock the Reward, does not award it, and does not bypass any of its
> settings.

This guide covers the full administrator workflow: creating and editing private Rewards,
recognising them in the admin console, and managing their assigned Players in the **Reward Player
Manager** - individually, in bulk, or by spreadsheet.

---

## Who can do this

Reward roles split by task:

- **Owners and Project Administrators** can do everything in this guide: set a Reward's
  visibility, create and edit Rewards, and manage the assigned Players list.
- **Moderators** can reach the **Players Manager** from a private Reward's row and add or
  remove assigned Players. Moderators cannot create Rewards or change a Reward's visibility,
  points, or other settings.
- The **User Manager** role cannot manage Reward visibility or assigned Players.

If a control described in this guide is missing for you, check your role on the Project.

---

## Part 1 - Understanding public and private Rewards

### The two modes at a glance

| | Public Reward | Private Reward |
| --- | --- | --- |
| Who sees it in the Rewards store | Every Player in the Project | Only assigned Players |
| Who can redeem it (Player self-service) | Any Player who meets its requirements | Only assigned Players who meet its requirements |
| Needs a player list | No | Yes - until you assign Players, nobody sees it |
| Default for new Rewards | Yes (**Public** is preselected) | Only if you select it |

### What the visibility switch does *not* change

- **Publication.** An unpublished Reward is hidden from everyone regardless of visibility.
  A private Reward still needs to be published to be redeemable by its assigned Players.
- **Unlocking.** If the Reward requires a Challenge (or other unlock condition), each
  assigned Player must still meet it.
- **Price and limits.** Points cost, stock ("overall limit"), and per-Player redemption
  rules continue to apply exactly as for a public Reward.
- **Categories and filters.** A private Reward still sits in the categories you assign -
  assigned Players just see it within them; other Players do not see it at all.

### Practical use cases

- **Invitation-only prizes** - a high-value Reward reserved for a shortlist of Players.
- **Cohort-specific rewards** - different Rewards for different departments, teams, or
  event participants, without cluttering everyone's store.
- **Staged releases** - prepare a Reward, then open it to one group at a time by adding
  Players.
- **Quiet replacements** - withdraw a Reward from new redemptions by switching it to private
  with an empty list, while its history stays intact.

### What unassigned Players experience

An unassigned Player does not see the private Reward anywhere in the store, feeds, search,
or category lists. If they try to open it directly through an old link or code, they get a
generic "not available" result - the platform does not reveal that a hidden Reward exists.

> **[Screenshot placeholder]** - the Rewards store in the Player app: two Players side by
> side, one public Reward visible to both and one private Reward visible only to the
> assigned Player.

---

## Part 2 - Creating a private Reward

Visibility is set on the Reward form, in the **Basic Settings** section.

### 1. Open the Reward Manager

From the Project's dashboard, open the **Reward Manager**. The page title is
**Reward Manager**.

### 2. Start a new Reward

Select **New Reward** (top right of the list).

> **[Screenshot placeholder]** - the Reward Manager list with the **Reward Settings**
> button, search bar, and the **New Reward** button highlighted.

### 3. Locate the visibility setting

Scroll to **Basic Settings**. The **Reward Visibility** field shows two options with short
descriptions:

- **Public** - "Visible to all players in this project."
- **Private** - "Visible only to assigned players."

**Public** is preselected.

A small help icon next to the label opens a popover summarising the rules:

> A public reward is visible to all players in this project, subject to the reward's
> existing requirements. / A private reward is only visible to players you assign to it. /
> Visibility is separate from publication, unlocking and redemption settings.

### 4. Select Private

When you select **Private** on a new (unsaved) Reward, the form shows:

> Players you assign can see and redeem this private reward, subject to its existing
> requirements. After saving, use the Players Manager link in the Rewards Manager to assign
> players.

You cannot pick Players yet - the player list only exists after the Reward is created.

### 5. Complete and save the Reward

Fill in the remaining fields (name, description, image, price, unlocking, overall limit,
admin-only option, and so on) and save as usual. The new private Reward now appears in the
Reward Manager with a **Private** tag and a **Players Manager (0)** link.

### 6. Assign Players

Open **Players Manager** from the Reward's row and add Players - see Part 5 and Part 6.

> Until you do, nobody can see the Reward - including you on the Player side.

---

## Part 3 - Changing a Reward's visibility

Edit the Reward (**Edit Reward** on its row) and change the **Reward Visibility** selection.
Assignments are **never deleted** by a visibility change - they are kept and reactivated
when the Reward returns to private.

### Public -> Private

On an existing Reward, selecting **Private** shows:

> Assigned players can see and redeem this private reward, subject to its existing
> requirements. Players who are not assigned will no longer see it in the rewards store.

Plus one of:

- If the Reward already has assigned Players (for example it was private before, or was
  public while a list was retained):
  > This reward currently has **N** assigned players.
  Switching to private immediately limits visibility to those N Players - everyone else
  loses sight of the Reward at once.
- If it has none:
  > No players are assigned to this private reward yet - no player will be able to see or
  > redeem it until players are assigned via **Manage Players**.

  The **Manage Players** link opens the Reward Player Manager. Saving with no
  assigned Players is allowed but leaves the Reward invisible to everyone.

> **[Screenshot placeholder]** - edit form set to **Private** showing the assigned-count
> note, and separately the zero-assignee warning with its **Manage Players** link.

### Private -> Public

Selecting **Public** shows:

> Existing assignments are retained but inactive while this reward is public - every player
> in this project can see it. Revert to private to reactivate them.

What this means in practice:

- Every Player in the Project can see and redeem the Reward (subject to its normal rules).
- The assignment list is kept intact but dormant. The **Players Manager** link disappears
  from the Reward's row while it is public.
- Switch the Reward back to **Private** later and the same list is active again - you do not
  need to re-add anyone.

### Save behaviour

The visibility note updates live as you toggle the options, before saving. Saving applies
the change immediately for Players. If you navigate away with unsaved changes, the admin
console's standard "leave site?" guard applies as on any admin form.

---

## Part 4 - Identifying private Rewards in the Reward Manager

### The visibility indicator

Every Reward row in the **Reward Manager** list shows its visibility inline with the other
status information:

> **Reward ID: 234** | *(green dot)* Published | **Private** | Categories: ...

The label is either **Public** or **Private**, with a small status icon.

### Players Manager (assigned count)

For a **private** Reward, the row's action links include:

> **Players Manager (N)**

where **N** is the number of Players currently assigned.

- **Players Manager (0)** is a strong signal the Reward is effectively live to nobody -
  open it and assign Players (or switch it back to public).
- Public Rewards show no Players Manager link - they need no list.

Other row actions (for reference): **Edit Reward** (Owners and Administrators only), and,
depending on Reward type and stock, **Voucher Codes**, **Redeem for Players**, and
**Redemption History**.

> **[Screenshot placeholder]** - Reward Manager list showing one Private row with
> **Players Manager (12)** and another with **Players Manager (0)**, plus a Public row
> without the link.

---

## Part 5 - Navigating the Reward Player Manager

The **Reward Player Manager** is the dedicated page for a private Reward's assigned list.
You reach it from:

- the **Players Manager** link on the Reward's row in the Reward Manager, or
- the **Manage Players** link in the edit form's zero-assignee warning.

### Page layout

- **Title:** **Reward Manager: Players**, with the context line **For Reward: <reward
  name>**. The breadcrumb trail above reads **Dashboard > Project Manager > Reward Manager >
  Players** - use it to jump back to the Reward Manager or Project without the browser's
  back button.
- **Assigned Players** section with the explanation:
  > These are the players who are allowed to see and redeem this reward. Other players in
  > this project will not see this reward at all.
- An **Add Players** button (top right of the header).
- A **Bulk Actions** row containing the **Remove Players** link.
- A search box with the placeholder **"Filter by player name or email"** and a **Clear**
  action.

### The assigned Players list

The table has two columns:

- **Player** - avatar, name, **Player ID**, and **email** ("Not available" when the account
  has no email). A **Suspended** tag appears next to suspended Players, and "That's you!"
  marks your own account if it is assigned.
- **Actions** - a **Remove from Reward** link per Player (see Part 7).

The list is paginated: when more results exist, a **See more players** link loads the next
page beneath the table.

### Empty and not-found states

- Nobody assigned yet:
  > There are no players assigned to this reward yet.
- Plus a persistent alert box (also shown above the list) on a zero-assignee private Reward:
  > No players have been assigned to this reward yet. Until at least one player is assigned,
  > no one will be able to see or redeem this reward **Add Players**

  The **Add Players** link opens the Add Players popup immediately.
- A search with no match:
  > This player is not found.

> **[Screenshot placeholder]** - the Reward Player Manager with a populated list: search
> box, Bulk Actions row, **Add Players** button, and one row's **Remove from Reward** link.

---

## Part 6 - Adding Players

All routes start with **Add Players** on the Reward Player Manager. The Add popup has two
tabs: **Select From List** and **Upload Excel File**.

> **Project membership is required.** The popup reminds you:
> "You may only assign players that are **already in this project**. If a player is not in
> this project yet, you must **invite him/her** to this project first. Assigning grants
> visibility only - the player must still unlock and meet all redemption requirements."
>
> The **invite him/her** link opens the Project's Players Manager so you can add the Player
> to the Project, then return. The list inside the popup only ever shows current Project
> members.

### A. Individual or multiple Players (from the list)

1. Select **Add Players**.
2. In the **Select From List** tab, find Players using the **"Filter by keywords"** search -
   the list already excludes Players assigned to this Reward, so everyone shown can be added.
3. Tick the checkbox beside each Player to add, or use the **select-all** checkbox in the
   column header to tick every Player shown on the current page. The "N selected" counter
   updates as you go.
4. If the Project spans multiple pages, after using the header select-all a bar appears:
   > Only the **N** on this page are selected. **Select all of the players in this project.**

   Use **See more players** / pagination to page through and tick more, or select the entire
   Project at once with that link.
5. Select **Next** to review the "Please confirm your selection" list.
6. Select **Confirm**.

### B. Every Project Player (select all)

To grant the Reward to the entire Project at once, use the
**"Select all of the players in this project"** option in step 4 above. It applies to all
current Project members, not just the visible page.

> Players who join the Project **later** are not added automatically - assign them when
> they join.

### C. Spreadsheet upload (Excel)

For long lists, use the **Upload Excel File** tab of the same popup.

1. Open **Add Players** and switch to **Upload Excel File**.
2. The tab shows the required format. Prepare your file:
   - **Format:** Excel **.xlsx** only.
   - **One column:** email addresses of existing Players, one per row.
   - **No header row** - do not include column titles.
   - **One sheet only**, with no hidden sheets.

   Example rows:

   ```
   alex@example.com
   jordan@example.com
   ```

3. In the **Upload a Spreadsheet** box, select **Select a file**, choose your **.xlsx** (the
   filename appears beside the button), then select **Upload**. The tab notes that only
   Excel (.xlsx) files are accepted (excluding Strict Open XML Spreadsheet).
4. Wait for the result summary. Each recognised Project member is assigned; rows that are
   not found in the Project or fail validation are reported per row while valid rows still
   apply.

> **[Screenshot placeholder]** - Add Players popup, **Select From List** tab (search box,
> header select-all checkbox, row checkboxes, "N selected" counter); and the **Upload Excel
> File** tab with the format instructions.

### Operation feedback

- Success toast after list-based adds: **"The Player(s) have been added!"**
- The Assigned Players table refreshes, and the Reward Manager row count in
  **Players Manager (N)** updates on the next list load.
- Adding an already-assigned Player is harmless - the assignment is idempotent and no
  duplicate is created.
- Upload feedback lists per-row outcomes for spreadsheet adds.

---

## Part 7 - Removing Players

Removing a Player revokes only their **visibility** of the private Reward.

### A. One Player (confirmation page)

1. On the Reward Player Manager, select **Remove from Reward** in the Player's row.
2. A dedicated page opens: **Remove Player from Reward**, with a back link
   ("**Back to Reward Manager: Players**") and a summary:
   > You are removing access to **<reward name>** from this player:
   > **<name> (<email>)**
   >
   > **What happens when you remove this player:**
   > - This player will no longer see this reward in the rewards store, and can no longer
   >   redeem it.
   > - Any rewards or points already awarded to this player are **NOT** affected.
   > - If this reward is public, this player can still see and redeem it - removal only
   >   affects players assigned to a private reward like this one.
3. Complete the standard confirmation (type the required word, then select **Proceed**).
   You return to the Reward Player Manager with the toast **"The Player(s) have been
   removed!"** and the row disappears.

> **[Screenshot placeholder]** - the Remove Player from Reward confirmation page.

### B. Multiple Players (bulk popup)

1. In the **Bulk Actions** row, select **Remove Players**.
2. The **Select From List** tab lists the **assigned** Players. Filter with **"Filter by
   keywords"** and page with **See more players**. Tick the Players to remove, or use the
   **select-all** checkbox in the column header to tick every Player on the current page.
   (The header select-all is per-page here - there is no cross-page "select all players in
   this reward" link, unlike the Add popup.)
3. Select **Next** to review the "Please confirm your selection" list.
4. Select **Confirm**. Success toast: **"The Player(s) have been removed!"** and the rows
   disappear.

### C. Clearing the list

To remove everyone, use the bulk **Remove Players** popup: select all Players on the page
(header checkbox), **Next**, **Confirm**, then repeat for the next page until the list is
empty. For very large lists, this page-by-page batching is the intended approach. The page
then shows the zero-assignee warning again ("No players have been assigned to this reward
yet...") - a useful reminder that nobody can see the Reward.

### Reassignment

Removed Players can be added again at any time. Reassignment restores visibility only; it
does **not** refund, replay, or reset anything - a Reward the Player already redeemed
before removal stays redeemed against their history.

---

## Part 8 - Important behaviours and considerations

### Visibility vs unlocking vs redemption (again, because it matters)

Assigning a Player answers only the question *"can they see this Reward?"*. Everything else
still applies:

- Locked Reward? The Player must still unlock it via the unlocking rule.
- Points price? Still deducted at redemption.
- Stock / overall limit / per-Player limits? Still enforced.
- Published? The Reward must be published for anyone to redeem it.

### Administrator redemptions bypass visibility

The **Redeem for Players** action (and the admin award path generally) is not restricted by
private visibility: an Owner, Administrator, or Moderator can redeem a private Reward for any
Player **in the Project**, whether or not that Player is assigned. This mirrors how the admin
console may also redeem locked Rewards on a Player's behalf. It is a support/operations
shortcut; it does not make the Reward visible to that Player in their own store.

> **[Screenshot placeholder]** - Reward Manager row menu showing **Redeem for Players** for
> a private Reward.

### Redemptions are never reversed by visibility changes

- Switching Public -> Private keeps every past redemption, including redemptions by Players
  who are no longer assigned.
- Removing a Player from a private Reward does not cancel or refund what they already
  redeemed; they keep managing those redemptions (collection, cancellation, refunds) as
  before.

### Notifications

Assigning or removing Players to a private Reward does **not** send the Players any email or
push notification. It is a silent visibility change - the Reward simply appears in (or
disappears from) their store. Tell your audience through your own channels if needed.

### Player leaves the Project

When a Player is removed from the Project (individually, in bulk, via spreadsheet, or
account deletion), their assignments to that Project's private Rewards are revoked
automatically. If they later **rejoin** the Project, the assignments do **not** come back -
re-add them to any private Rewards they should see. Their historical redemptions remain.

### Duplicating a Project or Topic

**Duplicate** copies each Reward's **visibility setting** - a private Reward duplicates as
private, a public one stays public. **Player assignments are never copied** (the copy has a
different Player base anyway). A duplicated private Reward therefore starts with
**Players Manager (0)** until you assign Players.

### Export / import project files

Project file **export** carries each Reward's visibility (Public or Private) so the setting
survives the round trip. **Assigned Players are not exported** - an imported private Reward
starts with no assignments, exactly like a duplicate. If you import a legacy file from before
private Rewards existed, its Rewards import as **public**.

### Admin-restricted Rewards and visibility

The **"Limit redemptions to Admins"** option (redeemable only by administrators) is separate
from visibility; a Reward can be both **Private** and admin-restricted. The assignment rules
above apply unchanged to the Player list.

### Suspending a Player

Suspension does not remove a Player's private-Reward assignments. An assigned-but-suspended
Player still cannot use the platform while suspended; when reinstated, their access to
private Rewards is exactly as before.

---

## Part 9 - Frequently asked questions

**If I assign someone, do they get the Reward automatically?**
No. Assignment only makes the Reward **visible** to them. They must still unlock it if it is
locked, and meet its points price and other redemption requirements like any other Reward.

**Who can see a private Reward before I add anyone?**
Nobody. That is expected - assign at least one Player via **Players Manager**. The admin
console warns you about zero-assignee private Rewards on the edit form and the Player
Manager page.

**A Player says the Reward "disappeared". What changed?**
Either the Reward was switched to **Private** and that Player is not assigned, or they were
removed from the Reward's list (or the Project). Check the Reward's visibility tag and the
**Players Manager (N)** count in the Reward Manager.

**Does assigning a Player to a private Reward add them to the Project?**
No. Assignment only works for existing Project members - invite them to the Project first.

**I switched a private Reward to public. What happened to my player list?**
It is retained but inactive while public. Switch the Reward back to **Private** and the same
list applies immediately.

**I switched a public Reward to private - can everyone still see it?**
No. The moment you save, only assigned Players see it. If nobody is assigned yet, save and
add Players promptly (the form warns you if the list is empty).

**Can I bulk-remove a private Reward from many Players via Excel?**
No - spreadsheets are for **adding** Players. Use the bulk **Remove Players** popup, selecting
Players per page (header select-all) until the list is clear.

**If a Player already redeemed a private Reward, then I remove them, do they lose it?**
No. Past redemptions, awarded items, points, and collection/cancellation rights are
unaffected by visibility or assignment changes.

**I need to give a private Reward to a Player who is not assigned - can I just redeem it for
them?**
Yes. As an Owner/Administrator/Moderator you can use **Redeem for Players** to award a
private Reward to any Player in the Project, assigned or not. They still will not *see* the
Reward in
their own store unless you also assign them.

**Do Players get a notification when they are added or removed?**
No. Assignment changes are silent - the Reward just appears or disappears in their store.

**What happens if a Player leaves and later rejoins the Project?**
Their private-Reward assignments are cleared when they leave and are not restored when they
rejoin. Re-add them where needed.

**Does Duplicate copy my player assignments?**
No. Duplicate (and file export/import) carries the **visibility setting** only. The copy
starts with an empty list.

**Why is the "Players Manager" link missing on some Rewards?**
Because they are public - public Rewards are visible to everyone and need no list. The link
appears only on **Private** Rewards.

**Is there a limit to how many Players I can assign?**
No separate limit - any current Project member can be assigned. Large spreadsheets are
processed row by row; failures are reported per row.

---

## Related documentation

- [Reward Manager: browse, create, and manage rewards](./manage-rewards.md) - the core
  reward workflow: list, create, edit, publish, delete, and fulfilment settings.
- [The User Manager role](../players/user-manager-role.md) - inviting and managing the
  Project roster.
- [Duplicating Projects, Topics, and Content](../content/duplicate.md) - what Duplicate
  carries across for private Rewards.
- [Importing and Exporting Project Files](../import-export/project-files.md) - how
  visibility and assignments survive a file round trip.

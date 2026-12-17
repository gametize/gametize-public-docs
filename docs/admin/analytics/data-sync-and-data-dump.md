---
title: Data Sync and Data Dump
description: Export your project's report data to your own Supabase database for dashboards and queries outside the admin console.
audience: admin
section: analytics
status: beta
---

# Data Sync and Data Dump: export report data to Supabase

## Overview

**Data Sync** and **Data Dump** export your Project's report data to your own analytics
database (a Supabase project you control), so you can build dashboards and run queries
outside the admin console. You open them from the **Analytics** module of a Project, on
the **Data Sync** tab.

> **Availability:** this feature is currently **Beta**. It appears on the **Data Sync**
> tab only after it has been enabled for your platform - contact Gametize support if you
> do not see the tab. The export modes, reports, and destination tables described here
> are the ones supported today; this guide is updated as the feature matures.

The tab offers two **export modes**:

| | Data Sync | Data Dump |
| --- | --- | --- |
| What it does | Publishes one **current snapshot** of the report. Your tables always hold the latest synced state - each new sync replaces the previous one. | **Appends a new full version** of the report and keeps every earlier version, so you build up a history you can trend over time. |
| Where the data lands | The snapshot tables (`gametize_completions` / `gametize_players` / `gametize_reward_redemptions` / `gametize_achievement_awards` / the three content tables) | The dump tables (`gametize_dump_completions` / `gametize_dump_players` / `gametize_dump_reward_redemptions` / `gametize_dump_achievement_awards` / the three `gametize_dump_*_content` tables), plus a version ledger (`gametize_dump_meta`) |
| Good for | Live dashboards that should always show "now" | Period-end reporting, audits, before/after comparisons |

Both modes support the same five reports, selectable per run:

- **Completions Report** - one row per Challenge completion (who, what, when, points).
- **Players Report** - one row per Player with their statistics for this Project.
- **Reward Redemptions Report** - one row per reward redemption transaction (who, which
  reward and option, points spent, when redeemed, whether collected). Same rows as the
  **Reward Redemptions** report download in the admin console.
- **Achievement Awards Report** - one row per achievement unlocked by a Player (who,
  which achievement, when). Same rows as the **Achievements Unlocked by Players**
  report download.
- **Project Content Report** - the structure of your Project: one row for the Project
  itself, one row per Topic, and one row per Challenge, each with a JSON detail
  payload. It lands in **three tables** per mode (e.g. `gametize_project_content`,
  `gametize_topic_content`, `gametize_challenge_content`) that always publish
  together as one version.

### When to use each mode

Use **Data Sync** when your external dashboard should always reflect the current state.
Use **Data Dump** when you want to keep the state as it was at a point in time - for
example, a weekly export you can compare week over week.

### A simple example of successive dumps

Your Project currently has 3 completions. You run a **Dump** of the Completions Report:
Supabase receives 3 rows, all stamped with that run's Dump ID (say `D-18`) and the time
the run started.

A week later, two more Players have completed Challenges (5 total), and one earlier
completion has been deleted. You run a Dump again: Supabase receives **5 new rows**
stamped with the new Dump ID (`D-22`). The `D-18` rows stay exactly as they were -
including the deleted completion, as it was at that time. Your dump table now holds
both versions side by side (8 rows across two Dump IDs), and you can query any single
version by its Dump ID.

---

## Who can use this

| Role | View the tab and run history | Set up / check / disconnect the destination | Start a sync or dump | Change Player Export Settings |
| --- | --- | --- | --- | --- |
| **Project Owner** | Yes | Yes | Yes | Yes |
| **Project Administrator** | Yes | Yes | Yes | Yes |
| **Moderator** | Yes | Yes | Yes | View only (controls disabled) |
| **User Manager** | No | No | No | No |

The feature must also be enabled platform-wide by a **super administrator**. If it is
off, the Data Sync tab does not appear and no runs can be requested - contact the Gametize
support team to have it enabled for your account.

> **Note:** the first Data Sync export can take a while to appear - runs happen in the
> background, not in the browser.

---

## Setting up the destination (Supabase)

You connect each Project to one Supabase project of your own. You will need:

- A Supabase project (its **project reference** - lowercase letters and digits, 13-20
  characters, found in your Supabase project settings; URLs are not accepted).
- A **secret API key** created in Supabase under API keys (it starts with `sb_secret_`).

> **[Screenshot placeholder]** - the Data Sync tab with the Destination Setup card and
> the editable form: Supabase Project Reference and Supabase Secret API Key fields, and
> the **Save Destination** button.

### Steps

1. Open your Project's **Analytics**, then select the **Data Sync** tab.
2. Expand **Set up Supabase**. Copy or download the maintained **setup SQL** - this is
   the single source of truth for the database objects the platform needs. Do not
   hand-write tables; always use the script from this screen.
3. In your Supabase project, open **SQL Editor -> New Query**, paste the SQL, and run it.
   The script is safe to re-run at any time.
4. Back in the admin console, enter your **Supabase Project Reference** and **Supabase
   Secret API Key**, then select **Save Destination**.
5. The console runs a read-only **Check destination** automatically after saving. You
   can also select **Check destination** any time. A successful result shows
   **Connection verified**, the core completions confirmation, and compact
   **Ready** / **Setup required** / **Not verified this check** groups: one
   line per report saying which export modes its tables support (Sync, Dump,
   or both), or which setup-script section a re-run installs. A report the
   check could not confirm is listed under **Not verified this check** -
   never as a setup issue. The full result is saved with the check, so
   reloading the page shows the same lines (with the same **Last checked**
   time) until the destination changes - editing the reference or key clears
   it and asks for a fresh check.

   The check only **reads** - it writes nothing to Supabase and does not sync any data.

Your secret key is stored securely and is never shown again after saving. To replace it,
paste a new key and save again. To detach the Project from Supabase entirely, use
**Disconnect Supabase** (this does not delete anything in your Supabase project).

### Already using Data Sync? What to add before your first dump, content, redemptions, or awards export

Nothing new is required per report, but the dump tables, the Project Content
tables, the Reward Redemptions tables, and the Achievement Awards tables are
added by newer versions of the setup script. **Re-run the full setup SQL from
the Destination Setup card once** against your Supabase project. It only **adds** the Data
Dump, content, redemptions, and awards tables - your existing snapshot tables, published
data, and pointers are untouched, and syncs keep working before and after.

Until you do, everything keeps working for the reports you already use, but the
console will tell you:

> Data Dump needs a Supabase update: re-run the setup SQL from the Destination Setup
> card above against your project to install the Data Dump tables. Data Sync is
> unaffected and keeps working.

> The Project Content report needs a Supabase update: re-run the setup SQL from
> the Destination Setup card above against your project to install the content
> tables. The other reports are unaffected and keep syncing.

> The Reward Redemptions report needs a Supabase update: re-run the setup SQL
> from the Destination Setup card above against your project to install the
> redemptions tables. The other reports are unaffected and keep syncing.

> The Achievement Awards report needs a Supabase update: re-run the setup SQL
> from the Destination Setup card above against your project to install the
> awards tables. The other reports are unaffected and keep syncing.

---

## Running a Data Sync

> **[Screenshot placeholder]** - the Start an Export card with **Export mode: Data Sync**
> selected and the **Report** dropdown.

1. On the **Data Sync** tab, under **Start an Export**, select export mode
   **Data Sync** (preselected).
2. Choose the **Report**: Completions Report, Players Report, Reward Redemptions
   Report, Achievement Awards Report, or Project Content Report.
3. Select **Start Export**. The console confirms: *"The sync has been queued. It will
   appear in the Sync History below once it progresses."*

**How repeat syncs behave:** each sync exports the report's full current result set and
then **replaces** the snapshot table for this Project - the destination never accumulates
history in sync mode. The five reports sync **independently**: a Completions sync
only replaces the Completions snapshot and never touches the Players, Reward
Redemptions, Achievement Awards, or Project Content ones (and vice versa). If
the source data has emptied since the last sync, the next successful sync publishes an
empty snapshot, so your dashboard correctly shows nothing rather than stale rows.
For **Achievement Awards**, an award revoked by an admin (or an achievement deleted
outright) disappears from the next snapshot, so the table always mirrors the current
report.

---

## Running a Data Dump

> **[Screenshot placeholder]** - the Start an Export card with **Export mode: Data Dump**
> selected, showing the plain-language description under the mode options.

1. On the **Data Sync** tab, under **Start an Export**, select export mode
   **Data Dump**.
2. Choose the **Report** - **Players Report**, **Completions Report**, **Reward
   Redemptions Report**, **Achievement Awards Report**, or
   **Project Content Report**. Each dump exports the report's **full current
   result set** into its own dump table (the Project Content Report into its
   three dump tables, all stamped with the same Dump ID).
3. Select **Start Export**. The console confirms: *"The dump has been queued. It will
   appear in the Sync History below once it progresses."*

A dump never modifies the sync snapshot tables, and a sync never touches the dump tables -
the two modes can be used freely on the same destination.

### Identifying a dump in Supabase

Every exported row carries two stamps:

- **Dump ID** - a unique label for the run, shown in the Sync History as
  `Dump ID: D-<Run ID>` (e.g. Run 18 -> `D-18`). In Supabase it is the `dump_id` column
  of `gametize_dump_players` / `gametize_dump_completions` /
  `gametize_dump_reward_redemptions` / `gametize_dump_achievement_awards` / the three
  `gametize_dump_*_content` tables.
- **Dumped at** - one UTC timestamp (`dumped_at`), fixed when the run **starts**. It is
  the same on every row of that version, so you can tell exactly when each version was
  exported.

To review a specific version in Supabase, filter the dump table by `dump_id` - for
example `dump_id = 'D-18'` returns exactly that run's rows.

The version ledger table `gametize_dump_meta` records one row per dump with its report,
status (`in_progress`, `completed`, or `failed`) and final row count. Treat a version as
complete only when its ledger row says `completed` - a failed or interrupted version's
rows may exist but are not certified.

> **What the timestamp means:** `dumped_at` is the run's **start** time. While the run
> walks the report in batches, the source data can still change; each row carries the
> value it had **when its batch was read**, not a single instant for the whole report.
> For a quiet Project the difference is invisible; for a very active one, treat the
> version as "the report as of the start of the export, read gradually".

---

## Using the Project Content tables

The Project Content Report describes **what your Project contains** - Topics and
Challenges and their settings - while the Completions Report describes **what
Players did**. They join together on the IDs the platform assigns, so a single
query can answer questions like "which Challenge types get completed most?".

For Data Sync, the three current-state tables are:

| Table | One row per |
| --- | --- |
| `gametize_project_content` | the Project (counts + settings summary) |
| `gametize_topic_content` | Topic |
| `gametize_challenge_content` | Challenge **placement** (a Challenge added to two Topics has two rows) |

Each row carries typed columns for the fields you most often filter or group by
(type, publish state, points, durations, counts), plus a `payload` JSON column with
the rest of the item's configuration. **Answer keys for quiz-style Challenges are
never exported**, and email templates are excluded - the content report is safe to
use for structure analysis without exposing correct answers.

Example join - completions attributed to the content of the Topic the completion
was recorded in (Data Sync tables):

```sql
select c.completion_id, c.completed_at, c.points,
       ch.challenge_type, ch.published as challenge_published,
       t.topic_title
from   gametize_completions c
join   gametize_challenge_content ch
       on  ch.source_instance_id = c.source_instance_id
       and ch.project_id         = c.project_id
       and ch.topic_id           = c.topic_id
       and ch.challenge_id       = c.challenge_id
join   gametize_topic_content t
       on  t.source_instance_id = ch.source_instance_id
       and t.project_id         = ch.project_id
       and t.topic_id           = ch.topic_id
where  c.source_instance_id = '<your instance id>'
  and  c.project_id = <your project id>;
```

Match **all four** keys, including `topic_id`: `gametize_challenge_content`
holds one row per Challenge **placement**, so a Challenge that sits in two
Topics has two rows. Joining on `challenge_id` alone fans every completion out
to each placement and double-counts it. Matching `c.topic_id = ch.topic_id`
attributes each completion to the placement it actually happened in. (If you
ever want per-Challenge content regardless of Topic, join on `challenge_id`
alone deliberately - but then `DISTINCT` the content columns or you multiply
the completion rows.)

For Data Dump, join the `gametize_dump_*` twins the same way, but pin each
dataset to its own version: every dump run gets a different `dump_id` per
report, so filter `c.dump_id = '<completions dump id>'` and
`ch.dump_id = '<content dump id>'` (plus `t.dump_id` for the Topic table) with
the IDs from `gametize_dump_meta` for the runs you want to compare - there is
no shared dump ID across reports.

Content and completions publish **independently**, so the two reports can be
minutes-to-days apart in freshness. The `gametize_sync_meta` table shows the last
published run and time per report (`dataset` = `completions`, `players`,
`reward_redemptions`, `achievement_awards`, or
`content`) - check the gap before trusting an exact cross-report total.

---

## Using the Reward Redemptions tables

The Reward Redemptions Report describes **every reward redemption transaction** -
the same rows as the **Reward Redemptions** report download. One row per
redemption, keyed by `redemption_id`: a Player who redeems the same Reward twice
has two rows (two distinct ids), so redemptions never collapse together.

For Data Sync, `gametize_reward_redemptions` holds the current snapshot:

| Column | Meaning |
| --- | --- |
| `redemption_id` | The redemption transaction's stable id (the row key) |
| `reward_id` / `reward_title` | Which Reward was redeemed (`reward_id` matches the Project Content report's reward catalogue) |
| `reward_option_id` | Chosen Reward option, when the Reward has options |
| `user_id` | Who redeemed it (matches `gametize_players.user_id`) |
| `team_id` / `team_name` | The Player's Project team, when the Project has teams |
| `points_redeemed` | Points spent on this redemption (positive) |
| `redeemed_at` | When the redemption happened |
| `collected` / `collected_at` | Whether (and when) the Player collected the reward |
| `user_name` / `user_email` | Only when the Player Export Settings switches are on |

The `payload` JSON column carries the rest: reward option label, delivery
sub-type, country, custom field values, and the gated profile-photo link.

**Sync behaviour:** a sync **replaces** the whole snapshot. A redemption whose
collection status changed appears with its new values on the next sync, and a
redemption **cancelled** in the admin console (points refunded) simply disappears from
the next snapshot - the same way the downloaded Excel only shows current rows.

Example join - every redemption with the Player's total points (Data Sync
tables):

```sql
select r.redemption_id, r.reward_title, r.points_redeemed, r.redeemed_at,
       p.points as player_total_points
from   gametize_reward_redemptions r
join   gametize_players p
       on  p.source_instance_id = r.source_instance_id
       and p.project_id         = r.project_id
       and p.user_id            = r.user_id
where  r.source_instance_id = '<your instance id>'
  and  r.project_id = <your project id>;
```

To read Reward details (description, store price, limits), look up `reward_id`
in the Project Content report's reward catalogue
(`gametize_project_content.payload -> 'rewards'`, where each entry's
`rewardId` is the same Reward id).

For Data Dump, the same rows land in `gametize_dump_reward_redemptions`,
stamped with the run's `dump_id` / `dumped_at` - every dump version is the
full report as of that run, so you can trend redemptions between versions.

---

## Using the Achievement Awards tables

The Achievement Awards Report describes **every achievement unlocked by a
Player** - the same rows as the **Achievements Unlocked by Players**
report download. One row per award event, keyed by `award_id`. Under current
platform rules an achievement is awarded to a Player at most once, but the key
is the award event's own id (not the Player + achievement pair), so the export
stays correct if repeat awarding is ever supported.

For Data Sync, `gametize_achievement_awards` holds the current snapshot:

| Column | Meaning |
| --- | --- |
| `award_id` | The award event's stable id (the row key) |
| `achievement_id` / `achievement_title` | Which achievement was unlocked (`achievement_id` matches the Project Content report's achievement catalogue) |
| `user_id` | Who unlocked it (matches `gametize_players.user_id`) |
| `team_id` / `team_name` | The Player's Project team, when the Project has teams |
| `awarded_at` | When the achievement was unlocked |
| `user_name` / `user_email` | Only when the Player Export Settings switches are on |

The `payload` JSON column carries the rest: country, custom field values, and
the gated profile-photo link.

**Sync behaviour:** a sync **replaces** the whole snapshot. An achievement
**revoked** by an admin, or an achievement **deleted** from the Project, simply
disappears from the next snapshot - the same way the downloaded Excel only
shows current rows. Nothing in the table tells you an award was removed; read
it as "the awards that exist now".

Example join - every award with the Player's total points (Data Sync tables):

```sql
select a.award_id, a.achievement_title, a.awarded_at,
       p.points as player_total_points
from   gametize_achievement_awards a
join   gametize_players p
       on  p.source_instance_id = a.source_instance_id
       and p.project_id         = a.project_id
       and p.user_id            = a.user_id
where  a.source_instance_id = '<your instance id>'
  and  a.project_id = <your project id>;
```

To read achievement details (description, icon, award points), look up
`achievement_id` in the Project Content report's achievement catalogue
(`gametize_project_content.payload -> 'achievements'`, where each entry's
`achievementId` is the same achievement id). To see achievements that are
**configured but never yet awarded** beside the ones that have been,
`LEFT JOIN` from the catalogue rather than from the awards table:

```sql
select (elem ->> 'achievementId')::bigint             as achievement_id,
       elem ->> 'achievementTitle'                     as achievement_title,
       count(a.award_id)                               as awards
from   gametize_project_content c
cross  join jsonb_array_elements(c.payload -> 'achievements') as elem
left   join gametize_achievement_awards a
       on  a.source_instance_id = c.source_instance_id
       and a.project_id         = c.project_id
       and a.achievement_id     = (elem ->> 'achievementId')::bigint
where  c.source_instance_id = '<your instance id>'
  and  c.project_id = <your project id>
group  by 1, 2
order  by awards desc;
```

(The `left join` keeps catalogue rows with zero awards - a plain join would
drop them, and content and awards publish independently, so read the freshest
content version for the catalogue side.)

For Data Dump, the same rows land in `gametize_dump_achievement_awards`,
stamped with the run's `dump_id` / `dumped_at` - every dump version is the
full report as of that run, so you can trend which achievements were being
unlocked between versions. Earlier versions are frozen: an award revoked after
a dump keeps showing in that dump's version.

---

## Run history and troubleshooting

The **Sync History** table lists every run for this Project: **Mode** (Sync | Dump),
**Report**, **Status**, the starting **Admin**, **Timestamps** (Requested / Started /
Finished), and **Rows** (acked / total). Dump rows also show their **Run ID** and
**Dump ID** tags. Select **Show more results** to page further back.

> **[Screenshot placeholder]** - the Sync History table with one completed Sync row and
> one completed Dump row, the Dump row showing its Run ID and Dump ID tags.

Statuses: **Queued** -> **Running** -> **Succeeded** / **Failed** / **Cancelled**.
Reload the tab while a run is active to see live progress.

### Recognising outcomes

| What you see | What it means |
| --- | --- |
| **Succeeded** with rows `5 / 5` | All rows were confirmed by Supabase. |
| **Succeeded** with rows `0 / 0` | An **empty run is a success** - the report had no qualifying rows right now. A sync publishes an empty snapshot; a dump records an empty version. |
| **Failed** | The run stopped with a problem. The history row shows a short reason under the report name. |
| **Cancelled** | The run was cancelled (e.g. the feature was switched off platform-wide while it was queued). |
| Dump **Succeeded** but `gametize_dump_meta` shows `in_progress` or `failed` for that Dump ID | The version is **not** certified. Check the ledger row's status and error before using that version. |

### Common messages and fixes

| Message | What to do |
| --- | --- |
| "The setup script has not been run against this project reference." | Run the setup SQL (Copy/Download from **Set up Supabase**) in your Supabase SQL editor, then **Check destination** again. |
| "The Supabase tables do not match this platform." | Re-run the setup SQL - it is safe and only adds what is missing. |
| "Supabase refused the saved secret key." | Generate a current secret key in Supabase, paste it into the destination form, save, and check again. |
| "Data Dump needs a Supabase update..." | Re-run the setup SQL once to install the Data Dump tables (see *Already using Data Sync?* above). Data Sync is unaffected. |
| "The Project Content report needs a Supabase update..." | Re-run the setup SQL once to install the content tables (same section of the script). The other reports are unaffected. |
| "The Achievement Awards report needs a Supabase update..." | Re-run the setup SQL once to install the awards tables (same section of the script). The other reports are unaffected. |
| "The dump tables were not found..." (history row) | Same fix - the dump tables were missing when the run started. Re-run the setup SQL, then start the dump again. |
| "The destination tables were not found..." (history row, content run) | The content tables were missing when the run started. Re-run the setup SQL, then start the content export again. |
| "A sync or dump is already queued or running for this Project." | Only one export can run per Project at a time, across both modes and reports. Wait for it to finish. |
| "Too many sync runs were requested for this Project recently." | A per-Project hourly rate limit applies (shown under the Start Export button). Try again later. |
| "The destination could not be reached." | Transient network/Supabase issue. Settings are intact - try again later. |

**Check destination** is the first tool for any setup problem: it verifies the key, the
sync tables (completions, players, redemptions, achievement awards), the content tables,
and the dump tables, and says exactly which parts are proven. It never changes your saved
settings and never moves data.

---

## Things to know

- **Access.** You need your own Supabase project and permission to create an API key in
  it. The platform only ever talks to the Supabase project you configure, using the
  secret key you store there.
- **One run at a time.** A Project can have only one queued or running export at any
  moment - a dump cannot start beside a sync (either report, either mode).
- **Rate limit.** Exports are limited per Project per hour (the current limit and
  remaining count show on the Start an Export card).
- **Storage grows with dumps.** Each dump appends a **full copy** of the report, not just
  what changed. Ten weekly dumps of a 5,000-row report is 50,000 rows. Plan retention in
  your Supabase project accordingly (the setup script documents safe cleanup rules for
  abandoned sync rows; dump versions are yours to keep or prune by Dump ID).
- **The dump timestamp is the run start**, and rows are read gradually during the run -
  see *What the timestamp means* above.
- **Data Sync mode replaces, Data Dump mode appends.** Never point a dashboard that
  expects "latest only" at the dump tables, and never read history from the snapshot
  tables - they hold exactly one state.
- **Player Export Settings.** Three switches on the Data Sync tab decide how much
  Player detail the exports carry: **Include player names**, **Include player email
  addresses**, and **Include player-entered responses and media**. The last switch
  covers everything players put into a Challenge themselves - the text and form
  answers they type (including dates and numbers), the photos or videos they submit,
  and their profile photos. All three are **off by default** - nothing ships unless
  you enable it. When the responses and media switch is **off**, exports still carry
  the reporting facts (Player, Challenge, Topic, and Project references, dates,
  points, completion status) and any choice a Player made from options you
  predefined - for example a Quiz, Poll, Survey, or Personality Quiz answer, or a
  selected item or rating in a form - but leave out anything the Player typed or
  uploaded. A response that combines a predefined option with a written note or an
  attachment therefore keeps the option and drops the note and the file. Owner /
  Project Administrator only (others see the current state, disabled). Because this
  switch now covers more than the earlier media-only option, it starts **off for
  every Project, including Projects that previously turned media links on** - turn
  it on to resume exporting media links and to add response content. Changing a
  setting takes effect from the next successful sync or dump;
  a run already in flight stops rather than publish with settings you did not
  approve for it.
  For **Data Sync**, turning a switch off clears the previously exported values on
  the next successful sync (the snapshot is fully replaced). For **Data Dump**,
  published versions are frozen history - earlier dump versions keep whatever they
  contained, and only dumps started after your change reflect it (forward-only).
- **Deleting source data.** A sync snapshot reflects the current report - rows removed in
  the admin console disappear on the next sync. Dumps preserve what each version saw at
  its time.

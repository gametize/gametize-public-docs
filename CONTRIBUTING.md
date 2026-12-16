# Documentation standard - gametize-public-docs

How content in this repository is structured, named, written, and linked. Applies to
human writers and AI agents alike.

Read [AGENTS.md](AGENTS.md) first - its public-safety rules override everything here. If a
formatting rule ever conflicts with keeping content public-safe, keeping content public-safe
wins.

## Contents

- [Where content goes](#where-content-goes)
- [Filenames](#filenames)
- [Page structure](#page-structure)
- [Front matter](#front-matter)
- [Feature availability](#feature-availability)
- [Terminology](#terminology)
- [Voice and tone](#voice-and-tone)
- [Formatting](#formatting)
- [Links](#links)
- [Images and assets](#images-and-assets)
- [Line endings and encoding](#line-endings-and-encoding)
- [Review checklist](#review-checklist)

## Where content goes

```
docs/
+-- admin/                  Guides for people who set up and manage a project
    |   +-- index.md
|   +-- <area>/             Topic area, e.g. rewards/, content/, players/, analytics/
|   |   +-- index.md        Optional once an area grows beyond a few pages
|   |   +-- <page>.md
|   |   +-- images/
|   +-- images/             Assets for pages directly under admin/
+-- api/                    Administrator API reference (technical admin audience)
|   +-- index.md
|   +-- <page>.md
|   +-- openapi/            Machine-readable artifacts: specs (.yaml), examples (.json)
+-- player/                 Guides for people who participate
    +-- index.md
    +-- <area>/             e.g. getting-started/, rewards/, leaderboard/
    +-- images/
```

Rules:

- **Audience first, topic second.** Choose `admin/` or `player/` based on who acts, not who
  configures the feature. A feature with both an admin setup and a player experience gets
  two pages that link to each other.
- Group pages into an `<area>/` subfolder when a folder would otherwise hold many unrelated
  files. Reuse an existing area name before inventing a new one.
- Future categories are siblings of `admin/`, `api/`, and `player/`: `release-notes/`,
  `faq/`, `troubleshooting/`, `feature-overviews/`, `reference/`. Create one only when its
  first page exists, and give it an `index.md`.
- `api/` holds the Administrator API reference. Machine-readable artifacts (OpenAPI
  specifications, example documents) live in `docs/api/openapi/` and are the canonical
  public copies - platform-served documentation pages publish from them, never the other
  way around. Pages that embed or link an artifact use relative links within this
  repository.
- Every folder with content has an `index.md` that lists its pages with a one-line
  description of each.
- Never mirror internal folder names or internal document titles.

## Filenames

- Lowercase kebab-case: `private-rewards.md`, `passwordless-sign-in.md`.
- Name the topic, not the document type. Do not append `-guide`, `-doc`, `-manual`, or
  `-how-to` - everything here is a guide.
- No dates, version numbers, ticket keys, client names, or author initials in filenames.
- ASCII only; no spaces, underscores, apostrophes, or accented characters.
- Prefer the shortest name that is still unambiguous inside its folder.
- Keep a filename stable once published. Renames are worse than imperfect names - if you
  must rename, update every link to it.

## Page structure

Use this skeleton. Omit sections that add nothing, but keep the order and the headings.

```markdown
# <Feature>: <what the reader will do>

## Overview

<One or two short paragraphs: what it is and why a reader would use it.>

<If the feature is Beta, limited to some applications, or not fully released, add an
availability note here. See [Feature availability](#feature-availability).>

## Who can use this

<Role and access requirements, in user-facing terms. Omit if everyone can.>

## What you need first

<Prerequisites as a short list. Omit if there are none.>

## <Task section - a gerund or instruction, e.g. "Create a private reward">

1. Numbered steps, one action per step.
2. Name each control exactly as the interface shows it, in **bold**.
3. State what happens after the final step.

## <Optional second task section>

## Things to know

<Limitations, edge cases, and common misunderstandings.>

## Troubleshooting

<Symptom -> cause -> fix. Only for problems the reader can act on.>

## Related documentation

- [Page title](../area/page.md)
```

Guidance:

- **Title.** A sentence fragment that names the topic and the outcome. Do not prefix it with
  "User Guide:" - the folder already says that.
- Start with the common path. Put variants, bulk options, and advanced cases after it.
- One page answers one job. Split it when a reader would only need half of it.
- Write limitations as facts, not apologies: "Rewards cannot be deleted once a player has
  redeemed them" beats "unfortunately".
- Do not document behaviour you cannot confirm. Mark it:
  `> **TODO:** verify the current cooldown length against the product.` and report the open
  item. Never ship a guessed number. Pending, not-yet-live behaviour is described as intent,
  never as fact - see [Feature availability](#feature-availability).

## Front matter

Each content page starts with front matter so automation and future publishing tools can
filter and route it:

```markdown
---
title: Private rewards
description: Restrict a reward so only the players you assign can see and redeem it.
audience: admin
section: rewards
---
```

- `title` - matches the H1 exactly.
- `description` - one sentence, under 160 characters, used by search results and indexes.
- `audience` - `admin`, `player`, or `general`.
- `section` - the topic area folder name, or the category for pages without an area.
- `status` - optional. Allowed values: `general-availability` (the default when the key is
  omitted), `beta`, `limited-availability`, or `preview`. Use it on pages whose feature is
  not fully released, and update or remove it as the feature graduates. See
  [Feature availability](#feature-availability).
- Keep keys lowercase. Add no other keys unless a real consumer needs them.
- `index.md` files may omit front matter and lead with a short paragraph instead.

## Feature availability

Guides are not limited to fully released features. You may create and maintain a guide for a
feature that is **Beta**, supported only in some applications, or otherwise still under
development. Documentation should evolve alongside the feature rather than wait for general
availability.

### State availability plainly

For any page whose feature is not fully available to every reader, put a short note directly
after the Overview. Use this block (adapt the wording to the feature):

```markdown
> **Availability:** <what works today, and where>.
> <what is not yet supported, stated as fact, per application or audience>.
> This guide is updated as support expands.
```

Rules for the note:

- Name the concrete surfaces the reader cares about (for example "admin console", "Player web",
  "mobile apps") and say which support the feature today.
- Describe pending behaviour as **intent**, not as something that works now: "Players will be
  able to ..." or "Player support is planned" - never imply the reader can rely on it today.
- **No release commitments.** Do not publish dates, versions, quarters, or "coming in X"
  promises unless already announced publicly. If timing is unknown, stop at "planned" or
  "pending".
- **No internal plan detail.** Documenting the feature does not permit describing how it is
  being built, staged, or scheduled internally: no feature flags, entitlement keys, rollout
  plans, engineering milestones, or unreleased components. The public-safety rules stay fully
  in force.

### Status values

| `status` | Use when |
| --- | --- |
| omitted / `general-availability` | The feature is released and supported as documented. |
| `beta` | The feature is public but labelled Beta or explicitly still maturing. |
| `limited-availability` | Released, but not across all applications, plans, or audiences. |
| `preview` | Configurable or viewable ahead of full support elsewhere. |

### Update as the feature evolves

- When support expands (new application, plan, or audience) or the feature graduates, update the
  affected pages in the same change: revise the availability note, adjust or remove the `status`
  key, and re-check links and indexes.
- Remove stale "not yet available" caveats as soon as they stop being true - an outdated warning
  is as much a defect as a missing one.
- Partial documentation is fine. Publish what is true today, and mark clearly what is not.

## Terminology

Use the terms the product uses on screen. Never use internal, legacy, or code names.

| Use | Do not use |
| --- | --- |
| **Project** (administrators) | Game, bundle, app |
| **Experience** (players) | Game, bundle, app |
| **Topic** (administrators) / **Content group** (players) | Quest, maki |
| **Content** | Item, task record |
| **Challenge** | Maki, internal content-type codes |
| **Player** | User, account, member (unless the UI says otherwise) |
| **Reward** | Prize, redeemable |
| **Points** | Score, credits (unless a specific feature names them otherwise) |
| **Team** | Group, cohort |
| **Completion** | Done flag, submission status |
| **Package** | Master |

Additional rules:

- Match the interface exactly for buttons, page titles, field labels, tab names, and
  messages - wrap them in **bold** the first time they appear in a step.
- Capitalise product feature names as the product does (for example **Reward Manager**,
  **Leaderboard**). Do not capitalise ordinary nouns ("the reward is private").
- Spell out an abbreviation once at first use, then use the short form. Avoid acronyms a
  reader would have to look up.
- Say "select", not "click" or "click on", for buttons and links; say "enter" for fields;
  say "choose" for options in a list.
- If the interface wording differs between administrator and player views, use the wording
  of the page's audience.

## Voice and tone

- Second person, present tense: "You assign players to the reward."
- Lead with the action, then the condition: "Select **Save** to publish the reward."
- One idea per sentence. Aim for short sentences and plain words.
- Explain why a step matters only when it prevents a mistake.
- No marketing language, no hype, no emoji, no exclamation marks in body copy.
- British spelling throughout ("organisation", "customise"), matching the product's existing
  public copy.
- Be inclusive and neutral. Avoid gendered examples; use synthetic names and
  `player@example.com` style addresses.
- Never name a client, a customer, a person, or an internal team in body copy.

## Formatting

- CommonMark-style Markdown. ATX headings only (`#`, `##`), one H1 per page, no skipped
  levels.

### Technical content customers need

Some features hand the customer a technical surface - a destination database they create
for themselves, an export file they parse, a key format they must recognise. Where the
feature is public-facing and the product itself shows or delivers that surface to the
customer, guides may document it to the depth the customer needs to configure, integrate
with, or use the feature:

- Table and column names, data types, and status values of **customer-owned** destination
  tables (for example the Supabase tables created by a setup script the customer runs).
- Copyable SQL examples and integration guidance that query only those customer-owned
  tables.
- Key and reference formats (e.g. "starts with `sb_secret_`"), with clearly synthetic
  placeholders - never real values.
- What is deliberately excluded from an export (e.g. quiz answer keys), since customers
  rely on that guarantee.

What stays out: the platform's own schema, internal code or route names, internal
configuration, secrets, and security mechanics. See
[AGENTS.md - public safety](AGENTS.md#highest-priority-public-safety).
- Setext headings (`===` underlines) are not used.
- Blank line before and after every heading, list, table, code block, and blockquote.
- Bullet lists use `-`. Ordered lists use `1.` and increment naturally.
- Wrap body text at about 100 characters where it does not distort lists, tables, or code.
  Do not hard-wrap inside table cells.
- Tables for comparisons, capability matrices, and option lists. Keep cells short. Always
  include the header row and a separator row.
- Numbered lists only for sequences that must happen in order.
- Fenced code blocks with a language tag for anything a reader copies, including sample
  spreadsheet values or file formats.
- Bold for interface controls. Italics sparingly, for emphasis only - never for a whole
  sentence.
- Blockquotes to reproduce interface text the reader will see, or to mark a caution. Do not
  use them for asides or internal notes.
- Use `---` on its own line between major parts of a long page; do not use it inside a
  section.
- Placeholders that are deliberate editorial markers, never shipped copy:
 - `> **TODO:** <what to verify and how>`
 - `> **[Screenshot placeholder]** - <what the image must show>`
  Resolve both before a page is published.
- No HTML in Markdown unless a renderer genuinely requires it.
- No inline styles, no font colour, no embedded scripts or iframes.

## Links

- Relative links within this repository for all internal references, using the exact
  filename: `[Assign players](./assign-players.md)`, `[Private rewards](../rewards/private-rewards.md)`.
- Always include the `.md` extension in relative links so plain-Markdown renderers work.
- Never link to internal engineering documentation, private repositories, internal wikis,
  staging URLs, or ticket systems. From a public repository these are dead links and an
  information leak.
- External links: point only to already-public destinations (`gametize.com` and its product
  pages, public app-store listings, public developer documentation). Verify each before
  committing.
- Link text describes the destination - no "here", "this link", or bare URLs.
- Update every affected `index.md` when a page is added, renamed, or removed, then search
  the repository for links to the old path.

## Images and assets

- Assets live in an `images/` folder beside the pages that use them.
- Filenames: lowercase kebab-case, prefixed with the page they belong to when helpful -
  `private-rewards-list.png`, `reward-visibility-setting.png`.
- Prefer PNG for screenshots and SVG for diagrams. Keep screenshots at the smallest size that
  stays legible, and do not commit huge originals.
- Every image gets meaningful alt text:
  `![The reward list showing a private reward tag on one reward](images/private-rewards-list.png)`
- Caption the takeaway, not the pixels, in surrounding text.
- Before committing any screenshot: crop away browser chrome and unrelated UI, and redact
  real names, emails, avatars, IDs, organisation branding, and anything client-specific.
  Use a demo account with synthetic data.
- Do not commit assets you cannot confirm are free to publish.
- Do not embed images from private storage or signed temporary URLs.

## Line endings and encoding

- UTF-8, no BOM.
- LF line endings only, on every operating system.
- ASCII punctuation in place of em/en dashes, arrows, and ellipses: use `-`, `->`, `...`.
- Trailing newline at end of file; no trailing whitespace.

## Review checklist

Before proposing a change:

- [ ] No internal implementation detail, code identifiers, platform schema, routes, or
      configuration. (Customer-facing integration detail the product exposes is allowed -
      see [Technical content customers need](#technical-content-customers-need).)
- [ ] No client names, credentials, personal data, or real account information.
- [ ] No confidential roadmap detail: unconfirmed dates, internal plans, or private
      development workflow.
- [ ] Beta / limited / preview features carry an accurate availability note and `status`
      front matter; pending behaviour is described as intent, not fact.
- [ ] No references to private repositories, internal docs, internal tickets, or internal
      workflow.
- [ ] Screenshots and sample data are synthetic and public-safe.
- [ ] Terminology table followed; UI labels match the product.
- [ ] Page follows the skeleton and has front matter.
- [ ] Filename, folder placement, and `index.md` entry are correct.
- [ ] All links resolve; no TODOs left unreported.
- [ ] LF, UTF-8, no trailing whitespace.
- [ ] Nothing staged or committed unless the user asked for it.

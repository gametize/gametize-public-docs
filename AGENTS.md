# Agent instructions - gametize-public-docs

Source of truth for every AI agent working in this repository (Cursor, VS Code Copilot,
Claude Code, and automation). `.cursor/rules/project.mdc` points here.
`.github/copilot-instructions.md` is only `../AGENTS.md`. Do not duplicate these
instructions.

**This repository is public.** Everything you write can be read by anyone, including
competitors and the general public. Treat a public-safety breach as more serious than an
incomplete page.

## Highest priority: public safety

Apply this check to **every file you create or edit**, including rules, skills, templates,
and tooling config - not only guide content.

Never include:

- Internal implementation detail: source code, file or class names, package structure,
  the platform's own database tables or columns, server routes, framework or library
  names, build or deployment behaviour, hosting or infrastructure detail.
- Internal configuration: config files, config keys, feature flags, build profiles,
  environment names, plan or entitlement keys, rate limits, or secrets.
- Non-public endpoints or integration internals: internal API paths, request or response
  field names that are not published, webhook internals.
- Anything confidential: credentials, keys, tokens, personal data, real customer emails,
  real player names, or account IDs.
- Client-specific information: client names, custom deployments, bespoke features, pricing,
  contract terms, or anything agreed with one customer only.
- Confidential roadmap detail: unpublished release dates, internal version planning, or
  features not yet cleared for any public mention. (Documenting a Beta or in-development
  feature is allowed - see "Feature availability" below. What stays private is the
  development plan behind the feature, not the feature itself.)
- Private repository locations, internal documentation paths, internal ticket keys,
  branch names, release processes, or other internal development workflow.
- Screenshots or sample files containing real data. Use clearly synthetic examples.

**Customer-facing technical detail is not internal detail.** When a feature intentionally
exposes a technical surface to the customer, document that surface as far as the customer
needs it to configure, integrate with, or use the feature - even when it looks technical.
This includes destination database objects the customer creates in their own account
(table and column names from the setup script a customer runs), copyable SQL or query
examples against those customer-owned tables, key formats and where to obtain them,
published export file structures, and the published API contract (endpoint paths,
request and response fields, error codes) of a customer-facing API - held as the
canonical copy under `docs/api/openapi/`. Platform-served API documentation pages
publish from that canonical copy, never the other way around. Before publishing such
detail, confirm all of the
following:

- the feature itself is public-facing (it appears in the product and is documented or
  announced to customers);
- the technical surface is visible to or handed to the customer by the product (for
  example a downloadable setup script or an export the customer receives);
- the detail does not reveal the **platform's own** schema, internals, or security
  behaviour - the customer-facing destination schema is publishable; the internal source
  schema behind an export is not;
- no credentials, secret values, real customer identifiers, or live connection data
  appear - placeholders only (for example `sb_secret_...` as a format example, never a
  real key).

This exception is narrow: it permits what the customer needs to operate the integration,
nothing more. Every other public-safety prohibition above stays fully in force.

If a request needs one of the above to answer, **stop and say so** rather than writing a
compromise. Suggest the closest publicly safe wording, or ask the user to confirm the
detail is already public.

When rewriting from internal material, rewrite fully: do not carry over code identifiers,
file names, table names, or route paths that appear in internal sources. The one exception is
detail the customer needs and the product already exposes to them (see "Customer-facing
technical detail" above) - even then, take the wording from what the customer sees (the
setup script, the export, the interface), not from internal design documents.

## What this repository is

Public product documentation for Gametize. Currently Administrator and Player user guides;
later release notes, FAQs, feature overviews, and troubleshooting. It is not an engineering
wiki and not a staging area for internal docs.

## Before you write

1. Read [README.md](README.md) for scope and principles, and
   [CONTRIBUTING.md](CONTRIBUTING.md) for the documentation standard.
2. Read the target folder's `index.md` to see where the topic belongs and what already
   exists.
3. Check for an existing page on the topic before creating a new one. Prefer updating over
   duplicating.
4. Confirm the behaviour you are documenting is current. Where you cannot confirm it, keep
   the wording general and flag the gap in your summary instead of inventing detail.

## Writing rules

- Write for the audience named in the path: `docs/admin/` for people who manage a project,
  `docs/player/` for people who participate in one. State the audience in the page's
  front matter.
- Explain functionality, prerequisites, step-by-step usage, supported behaviour, and
  user-facing limitations. Do not describe how the product achieves them.
- Use the current terminology and the UI's own words for buttons, labels, pages, and
  messages (see [CONTRIBUTING.md - Terminology](CONTRIBUTING.md#terminology)). Never an
  internal or legacy code name.
- Second person, present tense, plain language. Short sentences. No marketing tone.
- Every page is self-contained but cross-linked: link related public pages with **relative
  links inside this repository only**.
- **Never** link to or name internal repositories, internal `docs/` paths, private URLs, or
  internal tickets. There is no valid external link from this repository to internal
  material.
- Do not link to public pages you have not verified exist. Broken links are a public defect.
- Keep role and permission statements at the level the interface shows them. If access is
  limited to certain plans, roles, or applications, say so in user-facing terms ("Requires a paid
  plan", "Available to project owners and administrators") - never by naming an internal flag,
  key, or configuration.
- Never expose how a security, fraud, rate-limiting, or abuse control works. Say only that a
  limit exists and what the user should do when they reach it.
- Never invent product behaviour, numbers, deadlines, or limits. If a required fact is
  unknown, insert `> **TODO:** verify <fact> against the product.` and report it.

## Feature availability

Guides may be written and maintained for features that are not yet fully released, including
features marked **Beta** in the product or features not yet supported across every application.
Documentation should grow alongside the feature, not wait for general availability. When you
write about such a feature:

- **State availability plainly and early.** Near the top of the page, say what a reader can use
  today, in which applications (for example "available in the admin console; player support
  coming"), and any user-facing limitations. Use the availability block described in
  [CONTRIBUTING.md - Feature availability](CONTRIBUTING.md#feature-availability).
- **Separate current from intended behaviour.** Do not describe pending behaviour as if it
  works now. Phrase future capability as intent, not fact, and never present it as a promise
  the reader can depend on.
- **No unconfirmed commitments.** Do not publish release dates, versions, target quarters, or
  "coming soon" guarantees unless they are already public. If timing is unknown, say only that
  support is planned or pending - no schedule.
- **No confidential plan detail.** Being allowed to document a Beta feature does not allow
  disclosing the internal roadmap, development timeline, engineering decisions, feature flags,
  or unreleased components behind it. Keep the public-safety rules above in force.
- **Use the front-matter `status` field** (`general-availability`, `beta`, `limited-availability`,
  or `preview`) so automation and editors can track and update pages as functionality changes.
- **Update progressively.** When part of a feature ships, expands to more applications, or reaches
  general availability, update the affected pages in the same change: refresh the availability
  block, the `status` field, and any "not yet available" caveats. Remove the limitations once they
  no longer apply rather than letting stale warnings stand.
- If you are unsure whether a feature is cleared for public mention at all, **ask before
  publishing** - documenting it is encouraged once the feature itself is public-facing, but a
  genuinely private feature stays private.


## Structure and filenames

Follow [CONTRIBUTING.md](CONTRIBUTING.md). Summary:

- Content lives under `docs/<audience>/<area>/<page>.md` (`area` optional for short guides).
- Lowercase kebab-case filenames, no `-guide` or `.md` duplication in the name, no dates,
  no version suffixes, no spaces or underscores.
- One topic per page. Split a page that answers two unrelated questions.
- Add or update the folder's `index.md` whenever you add, rename, or remove a page.
- New top-level categories go beside `docs/admin/`, each with its own `index.md`.

## Images and assets

- Store assets in `images/` next to the pages that use them (for example
  `docs/admin/rewards/images/`).
- Only commit assets you know are free for public use and contain no real customer or player
  data. Redact names, emails, avatars, IDs, and organisation branding from screenshots.
- Use lowercase kebab-case filenames and descriptive alt text. Reference with relative paths.
- Do not hotlink to private storage, internal buckets, or temporary links.

## Scope control

- Do exactly what was asked. Do not restructure folders, rename unrelated pages, sweep
  formatting across the repository, or "improve" pages outside the request.
- Do not migrate, copy, or mirror internal guides unless the request is explicitly to publish
  that content here - and then rewrite for a public audience rather than transplant.
- Ask before creating a new documentation category or changing the standard.

## Git

- **Never** `git add`, stage, commit, tag, push, or open a pull request unless the user
  explicitly asks. Leave changes in the working tree for review.
- Never rewrite history or force-push.
- Do not create branches in other repositories. Work only inside `gametize-public-docs`
  unless asked otherwise.
- If a secret or confidential item is already committed, report it immediately and stop;
  do not add more content around it.

## Output when you finish

Report, briefly:

1. Files created, changed, or removed, and why.
2. Public-safety check result - confirm the review above was applied to each file.
3. `TODO` items left for verification, and what evidence is needed to close them.
4. Anything you deliberately did not do, and why.

Keep the change unstaged so a human can review the diff.

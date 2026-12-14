# Gametize Public Documentation

Public-facing product documentation for **Gametize**. This repository is the single
source of truth for anything published to customers and the public: user guides, feature
overviews, release notes, FAQs, and troubleshooting articles.

> **This repository is public.** Every file, including agent instructions and tooling
> configuration, must be safe for unrestricted public access. See
> [Public safety](#public-safety).

## Purpose

- Give Administrators and Players clear, accurate, end-user documentation.
- Keep one authoring home for public content, separate from internal engineering docs.
- Support documentation automation and AI-assisted workflows with predictable structure,
  filenames, and terminology.

## What belongs here

| In scope | Out of scope |
| --- | --- |
| Administrator user guides | Internal engineering docs and design notes |
| Player user guides | Source code, database schema, internal configuration |
| Feature overviews | Non-public API endpoints or integration secrets |
| Release notes (public announcements only) | Client-specific arrangements and branding |
| FAQs and troubleshooting | Unreleased or unannounced functionality |
| Public product screenshots and diagrams | Screenshots or data containing real customer information |

Internal detail lives in the platform engineering documentation, not here. Do not link to
it, name it, or copy from it without rewriting it for a public audience.

## Repository layout

```
gametize-public-docs/
+-- README.md                  This file
+-- AGENTS.md                  Persistent instructions for AI agents (all tools)
+-- CONTRIBUTING.md            Documentation standard: structure, style, filenames
+-- .gitignore
+-- .cursor/rules/project.mdc  Thin Cursor pointer at this standard
+-- .github/copilot-instructions.md
+-- CLAUDE.md
+-- docs/
    +-- admin/                 Administrator guides   (audience: admin)
    |   +-- index.md
    +-- player/                Player guides          (audience: player)
        +-- index.md
```

Guides are grouped by audience first, then by topic area inside that audience
(for example `docs/admin/rewards/private-rewards.md`). New public documentation
categories - `release-notes/`, `faq/`, `troubleshooting/`, `reference/` - are added as
siblings of `docs/admin/`, each with its own `index.md`. Only create a folder when the
first page for it exists.

Folder routing rules and the page skeleton are in
[CONTRIBUTING.md](CONTRIBUTING.md).

## Documentation principles

1. **End-user perspective.** Describe what a person can see and do, what they need first,
   and what happens next. Never how the feature is built.
2. **Verifiable.** Every documented step matches the product as it behaves today. If a
   detail cannot be confirmed, mark it as needing verification instead of guessing.
3. **One topic per page.** A page answers one task or one question, and links to related
   pages rather than repeating them.
4. **Consistent terminology.** Current product terms only (Project, Topic, Challenge,
   Reward, Player). Legacy and internal names are not used. See
   [CONTRIBUTING.md - Terminology](CONTRIBUTING.md#terminology).
5. **Plain language.** Short sentences, second person, no jargon. A non-technical reader
   must be able to follow every instruction.
6. **Stable structure.** Predictable headings, filenames, and front matter so both people
   and automation can find and reuse content.

## Public safety

Before any change is proposed, confirm the content contains none of the following:

- Internal implementation detail: source files, classes, database tables or columns,
  server routes, infrastructure, hosting, or deployment behaviour.
- Internal or non-public endpoints, configuration keys, feature flags, or environment
  names.
- Credentials, API keys, tokens, or personal data of any person or customer.
- Client names, account identifiers, pricing, or commercial arrangements not already
  public.
- Unreleased, unannounced, or roadmap functionality.
- References to private repositories, internal documentation paths, internal ticketing,
  or development workflows.
- Screenshots, examples, or sample files containing real customer or player data.

Use generic placeholders in examples (for example `player@example.com`). If a technical
concept reaches the user interface, describe it in the words the interface uses - not its
internal name.

## Working in this repository

- AI agents must follow [AGENTS.md](AGENTS.md). Cursor, VS Code Copilot, and Claude Code
  reach it through thin pointer files (`.cursor/rules/project.mdc`,
  `.github/copilot-instructions.md`, `CLAUDE.md`) - the conventions themselves are not
  duplicated per tool.
- Writers follow [CONTRIBUTING.md](CONTRIBUTING.md) for format, style, and file naming.
- Propose changes through a branch and pull request so the public-safety review happens
  before merge. Do not commit or push unless you have been asked to.

## Current status

The repository structure and standards are in place, and the first reviewed user guides
have been migrated under `docs/admin/` and `docs/player/`. Each `index.md` lists the
published pages and the sections still to come. Further guides will be audited for public
suitability one at a time before they are added.

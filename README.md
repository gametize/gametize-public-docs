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
| Player user guides | Platform internals: source code, the platform's own database schema, internal configuration |
| Administrator API reference (guides + OpenAPI specification) | Non-public API endpoints or integration secrets |
| Feature overviews | Confidential roadmaps and internal development plans |
| Guides for Beta and in-development features (clearly labelled) | Confidential roadmaps and internal development plans |
| Release notes (public announcements only) | Client-specific arrangements and branding |
| FAQs and troubleshooting | Unconfirmed release dates or commitments to customers |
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
+-- .github/copilot-instructions.md  One-line pointer at AGENTS.md
+-- CLAUDE.md
+-- docs/
    +-- admin/                 Administrator guides   (audience: admin)
    |   +-- index.md
    +-- api/                   Administrator API reference (audience: admin, technical)
    |   +-- index.md
    |   +-- openapi/           Machine-readable specs and example files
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
   Beta and in-development features may be documented, as long as the page states
   clearly what works today, in which applications, and what is still to come. See
   [Feature availability](#feature-availability).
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

- Internal implementation detail: source files, classes, the platform's own database
  tables or columns, server routes, infrastructure, hosting, or deployment behaviour.
- Internal or non-public endpoints, configuration keys, feature flags, or environment
  names.
- Credentials, API keys, tokens, or personal data of any person or customer.
- Client names, account identifiers, pricing, or commercial arrangements not already
  public.
- Confidential roadmap or internal development plans: unpublished release dates,
  internal version planning, or features not yet cleared for any public mention.
  (Documenting a Beta or in-development feature itself is allowed - see
  [Feature availability](#feature-availability). What stays private is the plan
  behind it.)
- References to private repositories, internal documentation paths, internal ticketing,
  or development workflows.
- Screenshots, examples, or sample files containing real customer or player data.

Use generic placeholders in examples (for example `player@example.com`). If a technical
concept reaches the user interface, describe it in the words the interface uses - not its
internal name. Where a feature hands the customer a technical surface to work with (a
destination database they create, an export they parse), guides may document it as far as
the customer needs to configure or use the feature - see
[CONTRIBUTING.md - Technical content customers need](CONTRIBUTING.md#technical-content-customers-need).

## Feature availability

Not every documented feature is fully released. Guides may be created and maintained for
features that are in **Beta**, supported only in some applications, or otherwise still
under development - documentation evolves alongside the feature instead of waiting for
general availability.

Pages like this must:

- state plainly, near the top, what works today and in which applications, and what is
  pending (the availability block in [CONTRIBUTING.md](CONTRIBUTING.md#feature-availability));
- separate currently supported behaviour from intended behaviour, without presenting the
  latter as a promise;
- carry a front-matter `status` field (`general-availability`, `beta`,
  `limited-availability`, or `preview`) and be updated as the feature ships, expands, or
  graduates;
- avoid unconfirmed release dates or commitments, and never expose internal roadmaps,
  development plans, or implementation detail.

All public-safety requirements above continue to apply in full to Beta and in-development
features.

## Working in this repository

- AI agents must follow [AGENTS.md](AGENTS.md). Cursor reaches it through
  `.cursor/rules/project.mdc`; Claude Code through `CLAUDE.md`. VS Code Copilot loads
  `AGENTS.md` directly, and `.github/copilot-instructions.md` contains only `../AGENTS.md`.
  The conventions themselves are not duplicated per tool.
- Writers follow [CONTRIBUTING.md](CONTRIBUTING.md) for format, style, and file naming.
- Propose changes through a branch and pull request so the public-safety review happens
  before merge. Do not commit or push unless you have been asked to.

## Current status

The repository structure and standards are in place. The platform user guides live
under `docs/admin/` and `docs/player/` - this repository is the single source of
truth for public user guides. The Administrator API documentation - overview, the
project JSON reference, and the public OpenAPI specification under `docs/api/` - is
maintained here. Each `index.md` lists the published pages and the sections still to
come. Further guides (new features, FAQs, release notes) are written and reviewed
here directly.

### Maintaining the API reference

`docs/api/openapi/project-tools.yaml` is the canonical **public** copy of the
Administrator API specification. Any specification served from a Gametize product
page is published from this file - never edit a served copy independently. When a
documented Administrator API operation changes, update this specification and the
`docs/api/` guides together so they stay consistent with the product.


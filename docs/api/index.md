# Administrator API documentation

Reference for building tools against the **Gametize Administrator API** - the API
that creates and manages Project content (Topics, Challenges, Rewards, media)
from outside the admin console. It is the API behind AI-assisted content
workflows: an assistant or integration with your credentials can upload media,
import a complete project document, and create or update Projects, Topics, and
Challenges one at a time.

> **Availability:** the Administrator API is currently **Beta**. It is available on
> Gametize-powered client platforms once an Admin API client is issued for your
> account. It is not yet available on Gametize.com; availability there is planned.
> The documented operations and fields may still change while the API is in Beta.
> This index is updated as the API evolves.
>
> **TODO:** verify Gametize.com availability against the product before this
> section graduates from Beta.

## Who this is for

Technical readers building an integration or an AI-assisted workflow: a script,
an agent, or a third-party tool that manages project content through the API
instead of the admin console interface. If you only manage content by hand, you
do not need this section - see the [Administrator guides](../admin/index.md).

## What you can do today

The published subset covers nine operations:

| Area | Operations |
| --- | --- |
| Media | Upload an image, media, or document and get back a public URL to reference in content. |
| Projects | Create a complete project in one call by importing a project JSON document. Export any project back as that same document. Create a new project with basic fields. Update an existing project (partial update). |
| Topics | Create and update Topics inside a project. |
| Challenges | Create and update Challenges inside a Topic, including quiz options, survey choices, and custom form fields. |

Other Administrator API areas (player management, reports, and more) exist but
are not documented here yet. Do not call endpoints beyond the published
specification.

## Pages in this section

- [Administrator API overview](overview.md) - what the API is, two supported
  workflows, credentials, request conventions, and error handling.
- [Project JSON format for API import](project-json.md) - how to build a valid
  project JSON document: structure, supported Challenge types, quiz options,
  custom form fields, and import rules.
- [OpenAPI specification](openapi/project-tools.yaml) - the machine-readable
  contract for the nine operations (OpenAPI 3.0.3): fields, examples per
  Challenge type, and error codes.
- [Example project JSON](openapi/project-tools-example.json) - a complete,
  import-ready example project document.

## Authentication

Every operation needs Admin API client credentials: an `X-Admin-Client-Key` and
`X-Admin-Client-Secret` header pair issued for your platform. Contact your
Gametize account manager to obtain them. Each client is authorised per
operation - the credentials must carry the permission for the endpoint you
call, otherwise the API returns `403 forbidden`. This documentation is public;
the API endpoints it describes are not.

## For AI assistants

The four files listed above are the complete public contract. When building
requests:

- Do not invent Admin API paths beyond those in the OpenAPI specification.
- Start from `POST /api/admin/v1/projects/export.json` to read an existing
  project's current content before changing it. Its response is the complete
  project JSON document; the create and update endpoints accept flat form
  parameters for one resource, so that document is not a valid update payload.
- `challengeJson` (challenge create only; a JSON string) is required for quiz,
  quiz-repeat, prediction, survey, key, multi-field, and external challenges.
  The specification carries one named example per supported challenge type.
  Challenge update accepts flat fields only - it has no `challengeJson`.
- When generating challenge configuration JSON, prefer the generic keys
  (`configType`, `configValue`, `challengeRepeatFrequency`); the legacy keys
  remain supported - see [Project JSON format](project-json.md).

## Related documentation

- [Administrator API overview](overview.md)
- [Import and export project files](../admin/import-export/project-files.md) -
  the admin console feature that uses the same content format.
- [Administrator documentation index](../admin/index.md)

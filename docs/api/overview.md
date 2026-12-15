---
title: "Administrator API: create and manage project content programmatically"
description: What the Gametize Administrator API does, who can use it, and how to authenticate content-management requests.
audience: admin
section: api
status: beta
---

# Administrator API: create and manage project content programmatically

## Overview

The **Administrator API** lets your own tools manage Gametize project content -
upload media, build Projects, Topics, and Challenges, and export a project back
as JSON - without using the admin console screen by screen. It is the API
intended for integrations and AI-assisted content workflows.

> **Availability:** the Administrator API is in **Beta**. This section documents
> the published Project Content subset: nine operations for media upload,
> project import and export, and project / topic / challenge create and update.
> The API runs on Gametize-powered client platforms; it is not yet available on
> Gametize.com. Other Administrator API areas are not yet publicly documented.
> Request and response fields may still change while the feature is in Beta.

## Who can use this

Project owners and administrators on a platform where the Administrator API is
enabled. The API does not replace the admin console: it covers the documented
content operations only, and every call runs the same validation the admin
console applies.

## What you need first

- **Admin API client credentials** - an `X-Admin-Client-Key` and
  `X-Admin-Client-Secret` pair issued for your platform. Contact your Gametize
  account manager to request them. Credentials are issued per client, and each
  client is authorised for specific operations.
- **A platform host** - your API base URL,
  `https://<your-platform-host>/api/admin/v1`. Use the same host you use for the
  admin console.
- Keep your client secret safe. It is shown once when issued; treat it like a
  password.

## Authentication

Send both headers with every request:

```bash
curl -X POST "https://<your-platform-host>/api/admin/v1/projects/export.json" \
  -H "X-Admin-Client-Key: YOUR_CLIENT_KEY" \
  -H "X-Admin-Client-Secret: YOUR_CLIENT_SECRET" \
  -d "projectId=12345"
```

- A missing or invalid key/secret pair returns `401 unauthorized`.
- Valid credentials without the permission for that operation return
  `403 forbidden`.
- Invalid parameters return `400 invalid_request` with a message that names the
  problem.

## The two supported workflows

The nine published operations support two ways of working, described in full in
the [OpenAPI specification](openapi/project-tools.yaml).

### Workflow A: full project import

1. Read the [Project JSON format](project-json.md) and the
   [example document](openapi/project-tools-example.json) to build a valid
   project JSON document.
2. Upload any images or media via `POST /api/admin/v1/files/upload.json` and
   use the returned `fileUrl` in the document.
3. Create the project via `POST /api/admin/v1/projects/import.json` (send the
   JSON as `projectJson`, or as a `projectJsonFile` upload for large payloads).
   The response returns the new `projectId`.

### Workflow B: incremental content management

1. Create the project via `POST /api/admin/v1/projects/create.json` (basic
   fields only - it never imports content). The response returns the new
   `projectId`.
2. Create topics via `POST /api/admin/v1/topics/create.json` using that
   `projectId`. The response returns the new `topicId`.
3. Create challenges via `POST /api/admin/v1/challenges/create.json` using that
   `topicId`. Type-specific data (quiz options, custom form fields, answer keys,
   minigames) is sent as `challengeJson` - a JSON string; the specification
   carries one named example per supported challenge type.
4. Update the project, a topic, or a challenge via the matching
   `update.json` endpoint. Omit any parameter you want to keep; supply an
   explicit `false` to change a boolean to false. A new topic starts
   unpublished - publish it with `topics/update.json` once it has a published
   challenge.
5. Review the result via `POST /api/admin/v1/projects/export.json`.

Export is also useful **before** making changes: export an existing project to
see how its topics, challenges, rewards, and categories are currently
configured.

## Read versus write

Export returns the full project JSON document. The update endpoints accept
individual fields for one resource each (a project, a topic, or a challenge) and
cannot replace arbitrary nested project content - nested data such as quiz
options can be set when *creating* a challenge, but must be edited in the admin
console afterwards. Export never modifies anything.

## Request conventions

- All operations are `POST` with form parameters
  (`application/x-www-form-urlencoded`, or `multipart/form-data` when a file or
  a JSON document is sent).
- IDs returned by one call (such as `projectId`) are the inputs to the next.
- Boolean parameters: omit to keep the current value; send the value
  explicitly to change it.
- The maximum upload size for `files/upload.json` is 30 MB, matching the admin
  console file manager. Allowed types are images, PDF, and office documents.

## Things to know

- Import creates a **new** project on every call - it never updates an existing
  one.
- Export produces the same content file the admin console download produces,
  including the same exclusions (for example project alerts and scheduled
  publish/expiry settings are not exported); voucher codes for code rewards do
  not travel in the JSON. See
  [Import and export project files](../admin/import-export/project-files.md).
- Calling the API with credentials is subject to the same content validation as
  the admin console, so some values are adjusted or skipped rather than
  rejected - the response reports this through `partialImportWarning`.
- Do not expose your client secret in a player-facing integration. These
  credentials carry administrator permissions.

## Related documentation

- [Administrator API index](index.md)
- [Project JSON format for API import](project-json.md)
- [OpenAPI specification](openapi/project-tools.yaml)
- [Example project JSON](openapi/project-tools-example.json)

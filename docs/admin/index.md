# Administrator documentation

Guides for the people who set up and run a Gametize project: project owners,
administrators, and moderators.

Each guide explains what a feature does, who can use it, what to prepare, and the steps to
follow in the interface. Nothing here describes how the product is built.

## Account

- [Your account settings](account/account-settings.md) - update your profile and email,
  choose notification emails, set a password, enable two-factor authentication, or request
  account deletion.

## Administrator API

- [Administrator API documentation](../api/index.md) - reference for building tools
  against the API: content operations overview, the project JSON format, and the
  OpenAPI specification. (Beta.)

## Analytics

- [Data Sync and Data Dump](analytics/data-sync-and-data-dump.md) - export your project's
  report data to your own Supabase database, and query it from there. (Beta - must be
  enabled for your account.)

## Community

Set up and look after the discussion space where players post and comment.

- [Create and update boards](community/create-and-update-boards.md) - create, edit, publish, and
  delete discussion boards.
- [Reorder boards and pin posts](community/reorder-boards-and-pin-posts.md) - arrange board order
  and keep key posts at the top.
- [Moderate posts and comments](community/moderate-posts-and-comments.md) - publish, edit, move,
  and remove posts and comments.
- [Community settings](community/community-settings.md) - brand the community with a title,
  description, banner, and background.

## Content

- [Create and manage Content](content/manage-content.md) - browse the Content
  list, add Challenges and Flashcards, and use the shared settings that control
  points, repeats, limits, and messages.
- [Duplicate projects, topics, and content](content/duplicate.md) - copy structure and settings
  to reuse them without rebuilding.
- [Flashcards](content/flashcards.md) - add informational content that players
  read without earning points.
- [Flashcard navigation](content/flashcard-navigation.md) - link a Flashcard to one next-step
  destination in your Project or to a web page. (Currently admin-console configuration; player
  app support is still to come.)
- [Manage Topics](content/manage-topics.md) - create, edit, publish, schedule,
  categorise, reorder, archive, and delete the Topics in your project.
- [Moderate Completions](content/moderate-completions.md) - review player
  submissions, award bonus points, edit or delete completions, and complete
  Challenges for players.

## Dashboard

- [Project cards on your dashboard](dashboard/project-cards.md) - read what each project
  card shows and use its quick actions.
- [Organise projects on your dashboard](dashboard/organise-projects.md) - pin projects, group them
  into personal folders, and set your own order.
- [Your Billing Summary on Gametize.com](dashboard/billing-summary.md) - what the billing
  block and the plan details on your project cards tell you about your subscription.
  (Gametize.com only.)

## Import and export

- [File Manager](import-export/file-manager.md) - upload and reuse images and documents in a
  project, and get embed links for video files. (Availability depends on your platform.)
- [Import and export project files](import-export/project-files.md) - download a project or topic as a
  portable file and recreate it elsewhere.
- [Start a project from a template file](import-export/project-templates.md) - download a
  ready-made project template and import it as a new project.
- [Spreadsheet bulk imports](import-export/spreadsheet-bulk-imports.md) - use an Excel file to
  invite, organise, and reward many players at once.

## Players

- [Transfer project ownership](players/transfer-project-ownership.md) - hand owner-only control
  of a project to another account. (Self-service on Gametize-powered platforms; on Gametize.com
  it is handled by support.)
- [The user manager role](players/user-manager-role.md) - delegate roster management without
  giving access to content or settings.
- [Troubleshooting player sign-in](players/troubleshoot-player-sign-in.md) - help a player who
  cannot receive or use their verification code.

## Projects

- [Create a project](projects/create-a-project.md) - start a project from scratch, a template,
  or an imported file.
- [Start from a template](projects/templates.md) - copy a ready-made project, topic, challenge,
  or flashcard from the in-app Template Library.
- [Create a project with AI](projects/create-a-project-with-ai.md) - describe your audience and
  goals and let Gametize AI draft a project blueprint. (Rolling out; off by default today.)
- [Analyze this Project](projects/analyze-this-project.md) - an AI review of your project's
  content and player engagement, with recommendations. (Rolling out; off by default today.)
- [Project Admin Logs](projects/admin-logs.md) - the audit history of administrator actions in
  a project, with search, filters, and export. (Owner-only; plan-gated on Gametize.com.)
- [Your project home screen](projects/project-home.md) - the project's landing page in the
  admin console, and how to share it with players via link, code, QR, or live feeds.
- [Project settings](projects/project-settings.md) - edit the title, image, Project Code,
  support email, privacy, and advanced behaviour (Teams, Communities, comment limits).
- [Project Customizer](projects/project-customizer.md) - choose the menu buttons players see,
  and set the project's background images.
- [Pop-up Alerts](projects/pop-up-alerts.md) - show players a full-screen image or embedded
  web page when they enter the project.
- [Announcements](projects/announcements.md) - pin a short note to the project home or the
  Rewards section for players to see.
- [Custom Email Templates](projects/custom-email-templates.md) - rewrite the subject and body
  of the emails this project sends to players. (Paid plans on Gametize.com.)
- [Embed code and API access](projects/embed-and-api.md) - embed the project on your website,
  and find its API secret key (Enterprise platforms).
- [Publish and unpublish a project](projects/publish-and-privacy.md) - make a project live or
  hide it again, and control who can join with privacy and guest sign-in.
- [Project Tools overview](projects/project-tools.md) - find every manager and setting for a
  project from the Project Tools menu, by role.
- [Reset or delete a project](projects/reset-and-delete.md) - clear player activity or content,
  or remove a project permanently.

## Rewards

- [Reward Manager: browse, create, and manage rewards](rewards/manage-rewards.md) -
  browse and search your rewards, and create, edit, publish, and delete them, including
  collection, cancellation, and admin-only settings.
- [Private rewards](rewards/private-rewards.md) - restrict a reward to the players you assign,
  and manage that list.

## Coming to this section

Guides for these areas are being reviewed for publication and will appear here when ready:
getting started and platform settings.

## Related documentation

- [Player documentation](../player/index.md)
- [Repository overview](../../README.md)

---
title: Analyze this Project
description: An AI review of your project's content structure and player engagement, with scores and recommendations you can act on.
audience: admin
section: projects
status: limited-availability
---

# Analyze this Project

## Overview

**Analyze this Project** is an on-demand AI review of one of your **Projects**. It reads your
content structure - **Topics**, **Challenges**, points, settings - together with player activity
data (joins, participation, completions), and returns a written assessment:

- Three out-of-100 scores - **Overall**, **Engagement potential** (how engaging the content
  structure looks) and **Engagement performance** (what your players actually did) - with a
  short sentence tying them together.
- A **summary**, the **dimensions** considered, notable **findings**, and up to five concrete
  **recommendations**.
- Any **limitations** of the review, such as sparse data.

Use it as a second pair of eyes when a project underperforms, before a relaunch, or as a
periodic check. It is advice, not a report you file anywhere - nothing it produces changes your
project.

> **Availability:** this review is part of Gametize AI content generation, which is being
> rolled out gradually and is **off by default** on Gametize.com and on new Enterprise
> platforms. If **Project Tools** shows no **Analyze this Project** entry, the feature is not
> enabled on your platform yet - on self-hosted platforms, ask your platform administrator.
> Availability may change; nothing here depends on a release date.

## Who can use this

The **Project Owner** and **Project Administrators**. Moderators and User Managers do not see
the tool.

## Run an analysis

1. Open your Project and go to **Project Tools** > **General** > **Analyze this Project**.
   The description on the tile: "Evaluate how engaging your Project's content and structure may
   be, and how players are actually engaging based on available activity data."
2. The analysis runs as soon as the page opens - "Analyzing...". Producing the review can take
   a minute; keep the page open.
3. When it finishes, read the report under "Here's our analysis on the project: *your project
   name*".

There is nothing to configure and nothing to save. Each visit generates a fresh review, so
reload the page to run it again. If a run fails, the error card offers a **Try again** button.

## Reading the report

The page leads with a **Project context** panel - the numbers the review is based on: Topics and
Challenges count, Players joined, participating players, participation rate, completions, and
the timeframe covered (all time, or the recent window where that is more meaningful). If data
is thin, a note says so (for example "This project has no published topics yet, so content
analysis is limited").

Below it, the AI report contains:

| Section | What it gives you |
| --- | --- |
| Scores | Three out-of-100 scores - Overall, Engagement potential, Engagement performance - with one short sentence tying the scores to content quality vs observed activity. |
| Summary | The overall read on your project. |
| Dimensions | What was weighed - structure, variety, pacing, participation, and similar. |
| Findings | Specific observations, positive and negative. |
| Recommendations | Up to five next steps, phrased as actions. |
| Limitations | When present: what the review could not see or account for. |

The scores are the AI's interpretation of your setup and activity, not measured platform
statistics - treat them as directional. For hard numbers, use your project's analytics.

> **[Screenshot placeholder]** - the analysis page with the Project context tiles and the start
> of the report.

## Things to know

- **Read-only.** The review never edits your content. Act on the recommendations yourself in
  the relevant managers.
- **Re-generated every time.** The report is not stored, and it can differ between runs. Take
  notes or screenshots of a review you want to keep - there is no export button.
- **More players, more signal.** Early-stage projects with little activity get content-focused
  advice and an explicit note that engagement findings are limited.
- **It is AI-generated.** The page carries its own disclosure: the review "may not fully account
  for your specific context", so validate suggestions against what you know about your program.
- **Occasional failures.** If the service is unavailable you see "Analysis failed - Something
  went wrong. Please try again." with a **Try again** button.

## Troubleshooting

| Problem | Cause and fix |
| --- | --- |
| No **Analyze this Project** entry in Project Tools | The feature is not enabled on your platform, or your role is not owner/administrator. |
| "No project found for this analysis." | The link was opened without a project (or it no longer exists). Open it again from inside the Project. |
| Analysis feels generic or off-target | Thin activity data narrows what the review can say. Re-run after a period of player activity, or focus on the content-side recommendations. |

## Related documentation

- [Create a project with AI](./create-a-project-with-ai.md) - the other Gametize AI tool.
- [Project Tools overview](./project-tools.md) - where the tool sits.
- [Your project home screen](./project-home.md) - the content and activity the review reads.

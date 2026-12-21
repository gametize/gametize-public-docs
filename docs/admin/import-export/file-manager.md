---
title: File Manager
description: Upload and reuse images and documents in a project, and get embed links for video files.
audience: admin
section: import-export
status: limited-availability
---

# File Manager

## Overview

**File Manager** is a per-project library of files you upload once and reuse everywhere:
images for content and banners, PDFs, and documents you link players to. Instead of
re-uploading the same image on every form, pick it from your library.

> **Availability:** File Manager is a platform configuration. When it is enabled, it is
> available to project owners and administrators. When it is **not** configured for your
> platform you will not be able to open it - and the way it is hidden differs:
>
> - On **Enterprise platforms**, the **File Manager** tool still appears in **Project Tools**
>   but carries a **Locked** tag and the note "File Manager is not configured for this
>   platform. Please contact your system administrator."
> - On **Gametize.com**, File Manager is off by default and the **File Manager** tool does not
>   appear in **Project Tools** at all. To have it enabled, contact support.
>
> This guide describes the tool when it is enabled.

## Who can use this

The **Project Owner** and **Project Administrators**. The tool is not listed for Moderators or
User Managers.

## What you need first

- A project you administer, and File Manager enabled on your platform.
- Files in an accepted format: **images** (PNG, JPG, JPEG, GIF, BMP), **PDF**, and common
  **Microsoft Office documents** (Word, Excel, PowerPoint). Each file is limited to **30 MB**.

## Upload a file

1. Open the project, select **Tools**, and choose **File Manager**.
2. Under **Upload a File**, select the file input, choose your file, then select **Upload**.
3. The file appears under **Uploaded Files** with its filename and upload timestamp.

You can also upload straight from image pickers on content forms - they link to File Manager
so you can add a file, then choose it from the library.

## Find and organise files

The **Uploaded Files** list offers:

- **Search by filename** - type in the search box; use **Clear** to reset.
- **File type** filter - **All**, **PDF**, or **Image**.
- **Sort by** - **Filename**, **File Type**, or **Timestamp**, in **Ascending** or
  **Descending** order.

Select a filename to open the file in a new browser tab.

## Get an embed link for a video

The upload form accepts images, PDFs, and Office documents only, so a video (MP4) row appears
in your library only when it arrives by another route - for example duplicating a project that
contains a video, or a file your platform administrator adds. If such a row exists, it shows
**Get Embed URL**. Select it, then select **Copy** to put the embed web address on your
clipboard - paste it into rich-text content or an embed field wherever a video link is
accepted. Select **Cancel** to hide the box.

## Delete a file

On the file's row, select **Delete File** and confirm. Deleting removes the file permanently
from your library and platform storage. Content that took its own copy when the image was
placed (for example choosing a challenge image from the library) keeps working, but anything
that links directly to the file's address - a button, a rich-text link, or an embed - will no
longer display it. Delete only files you are sure are unused.

## Things to know

- **Files may be publicly accessible.** Anyone who knows a file's web address can open it, so
  never upload private or sensitive documents. Treat the library as a public media store.
- **Keep images small.** The page recommends staying below 500 KB per image so player screens
  load quickly.
- **Per project.** Each project has its own library; files do not carry across projects, and
  they are not included in project export files.
- **File Manager is not an import tool.** To bring content structure between projects, use
  [Importing and Exporting Project Files](./project-files.md).

## Troubleshooting

| Problem | Cause and fix |
| --- | --- |
| Upload is rejected | The format or size is not supported (30 MB max; images, PDF, Word, Excel, PowerPoint only). Convert or compress the file and try again. |
| No **File Manager** tool in Project Tools (Gametize.com) or a **Locked** tag (Enterprise platforms) | File Manager is not configured for your platform - ask your platform administrator (Gametize.com: contact support). |
| A file you deleted is still referenced | Re-upload a file with the same purpose and re-point the content to it from the file's form. |

## Related documentation

- [Project Tools overview](../projects/project-tools.md) - every manager and setting per
  project, by role.
- [Importing and Exporting Project Files](./project-files.md) - moving content between
  projects.

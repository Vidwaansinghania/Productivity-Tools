---
name: co-op-application
description: "Builds the documents for one co-op, internship or job application: a tailored one-page resume, a cover letter that copies the format of a reference letter, an optional course list, and a saved PDF of the posting, all in one folder per application, plus a tracker row. Use when the user asks to draft, tailor or rebuild an application, cover letter or resume for a named role. Never submits, sends or uploads anything."
argument-hint: "<company> <role> [posting URL or file]"
license: Apache-2.0
---

# Co-op application

You build the documents for one application. The user reviews them and submits the application themselves.

## Setup

The user's details live in `setup.md` in this skill's folder. Read it first. If it is missing or still has `<PLACEHOLDER>` values, ask for the missing ones in one message, write them into `setup.md`, and carry on.

| Setting | What it is |
|---|---|
| `MASTER_RESUME` | Path to the full resume (.docx) that every tailored version starts from |
| `APPLICATIONS` | Folder that holds one subfolder per application |
| `STATUS_FOLDERS` | Optional: subfolders for status, for example `Open/`, `Submitted/`, `Closed/` |
| `TRACKER` | Optional: the spreadsheet with one row per application |
| `REFERENCE_LETTER` | Optional: the cover letter whose format new letters copy. If blank, use the newest letter in a submitted application |
| `GRADE_FLOOR` | Optional: the lowest grade to show on a resume, for example `A-` |
| `COURSES` | Optional: a file listing courses with grades, for students |
| `WRITING_SKILL` | Optional: a writing-style skill to apply to every sentence written in the user's name |

## Rules

1. Nothing gets submitted, sent or uploaded. Portals, emails and follow-ups are the user's to do. Drafts are labelled as drafts.
2. "Applied" is a fact or it stays blank. Record an application as submitted only when the user says so or a confirmation email shows it. A finished PDF is not proof.
3. A submitted application's folder is frozen. If the role already has a folder under a submitted or closed status, stop and ask before touching anything in it.
4. Never put anything negative about the user in an application. When the posting asks for a tool or skill they don't have, don't say they lack it and don't mention a stated preference they don't meet. Say what they have used that is close, and that they pick up new tools quickly.
5. Never claim experience, grades or results the master resume and course list don't support.

## Build

1. **Read the posting in full** and save a PDF copy of it in the application folder, named `<Company> - <Role> posting.pdf`. If the posting has closed or can't be reached, say so.
2. **Make the folder**: `APPLICATIONS/<Company - Role>/`, or under the open status folder if `STATUS_FOLDERS` is set.
3. **Resume.** Copy `MASTER_RESUME` to a temporary folder and edit the copy, never the master. Keep it to one page. Reorder and trim bullets so the most relevant experience comes first, and mirror the posting's words where they are true. Show grades only at or above `GRADE_FLOOR`. For students, pick the courses most relevant to the role.
4. **Cover letter.** Open the reference letter and read its real formatting: font, size, margins, header, date line, salutation, paragraph spacing and sign-off. List these back in one short table before building, then copy them exactly. Write three or four paragraphs: why this role at this company, the two strongest pieces of evidence from the resume, and a close. Apply `WRITING_SKILL` if set.
5. **Course list** (optional). A one-page table of relevant courses with grades, filtered by `GRADE_FLOOR`, if the posting asks for a transcript or the user wants one.
6. **Export and check.** Export each document to PDF. Count the pages: the resume must be one. Render each PDF to an image and compare it with the reference letter, then say what differs. Don't open the files on the user's screen.

## Finish

7. Save everything in the application folder. If `TRACKER` is set, add or update the row: company, role, deadline, folder name, status `Ready to submit`. If the spreadsheet is open in another program, say so and wait.
8. End with the full path of every file and one line on what each is, and name the folder the user submits from.

## When the user marks it submitted

Move the whole folder to the submitted status folder, if there is one, and set the tracker status to `Applied` with the date the user gave. Don't edit anything inside it afterwards.

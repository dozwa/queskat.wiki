> **From the next alpha on.** Alpha 0.1.0 has one document per project; this page describes what comes with the next alpha.

> **TL;DR**
> - A thesis or a book can be **several markdown files**, one per chapter, in one project.
> - **Project** tab → **Make a project of several files…**. The open document becomes the first file.
> - Experts, background files, bibliography, live review and the AI are set **once for the whole project**.
> - Every file keeps **its own** plan, AI log and snapshots. **Export…** and **Disclosure…** can take the whole project.

The **Project** tab is not in the row as standard: add it under **Settings… → Text and look → Tabs of the side panel**.

## Step by step
1. Open the first chapter.
2. **Project** tab → **Make a project of several files…**. The editor writes one small file beside it, `<name>.queskat.json`, which lists the files in their order.
3. **Add** more files: a markdown file that is there, or a new, empty one. A file can be in one project only.
4. Click a file to **open** it (what is open is saved first).

## What the Project tab shows
Every file in its order with its words, the words its own plan sets, how far that plan is and how many of its points are made, and the words of all files together against a goal you set for the whole. The open file is counted as it is in the window, the others as they are on disk.

| You want to… | Do this |
|---|---|
| Change the order | The arrows beside a file |
| Rename a file | **Rename**. Its log and plan go along (the open one through **Move…**) |
| Take a file out | **Take out**. The file, its log and its plan stay where they are; it is a project of its own again |

## The whole project as one
For a file of a project, **Export…** and **Disclosure…** ask **Of**: this document, or the whole project.

- **Export of the whole:** all files in the project's order as one PDF or Word file, beside the project's file. Title, author and language come from the first file's front matter. Footnotes named alike in several chapters (`[^1]`) stay apart; pictures are found from the folder of the file that names them.
- **Disclosure of the whole:** made of the AI logs of all files, names the project and its files. Each file still has its own as well.

## May the AI read the other chapters?
As standard the AI sees only the file you ask in, so it stays with the chapter you work on. **The AI may read the other files of the project** (Project tab) changes that, and can be switched off at any time. Then the AI can list the files, search them for a word and read one, when a question reaches beyond the open chapter. It can change none of them; the log names what it read, and what it reads goes to your AI provider like the open document.

## Good to know
- **Open…** also takes the project's file and opens its first file.
- A document is found to be part of a project when a project file in its folder, or up to three folders above, lists it.
- The project's settings are kept in the editor's folder under `projects/project-<id>/`. The id is in the project's file, so renaming the file or moving the folder on the same computer keeps them.
- Nothing in a manuscript is changed by any of this.

**See also:** [[Plan and progress|Plan-and-progress]] · [[Exporting to PDF and Word|Exporting-to-PDF-and-Word]] · [[Disclosure|Disclosure]]

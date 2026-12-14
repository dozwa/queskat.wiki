> **TL;DR**
> - A thesis or a book can be **several markdown files**, one per chapter, in one project.
> - **Project** tab → **Make a project of several files…**. The open document becomes the first file.
> - Experts, background files, bibliography, live review and the AI are set **once for the whole project**.
> - Every file keeps **its own** plan, AI log and snapshots. **Export…** and **Disclosure…** can take the whole project.

The **Project** tab is not in the row as standard: add it under **Settings… → Text and look → Tabs of the side panel**.

## A new project
**New…** → **Markdown project** or **LaTeX project** makes a folder of its own with everything in it. You give the title, the authors and the names of the chapters (one per line).

- **Markdown project:** one `.md` file per chapter in `chapters/`, and the project's file with its title page.
- **LaTeX project:** `main.tex` and one `.tex` file per chapter, as LaTeX itself has it → [[Writing LaTeX|Writing-LaTeX]].

A folder that already holds files is refused, so nothing is written over.

## A project of files you have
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

- **Export of the whole:** all files in the project's order as one PDF or Word file, beside the project's file. Title, authors, date and abstract come from the project's **title page** (below). Headings stay at the level you wrote them. From 0.3.3 every file begins on a new page, and the list of references follows the last one on a page of its own, under a heading. Footnotes named alike in several chapters (`[^1]`) stay apart; pictures are found from the folder of the file that names them.
- **Disclosure of the whole:** made of the AI logs of all files, names the project and its files. For every exchange it says which file it belongs to. Each file still has its own as well.

## The title page of the project
**Project** tab → **Title, authors and abstract…** takes a title, a subtitle, the authors (one per line), a date and an abstract once for the whole project. They are kept in the project's file.

- In an export of the whole they are its front matter, and the front matter of the single files is left out there, also what else it holds (`lang:`, `csl:`). The language comes from the export's settings, the sources from the project's list.
- A file exported alone keeps its own front matter.
- A project without a title page is exported as before: the first file's front matter stands for the whole.

## May the AI read the other chapters?
As standard the AI sees only the file you ask in, so it stays with the chapter you work on. **The AI may read the other files of the project** (Project tab) changes that, and can be switched off at any time. Then the AI can list the files, search them for a word and read one, when a question reaches beyond the open chapter. It can change none of them; the log names what it read, and what it reads goes to your AI provider like the open document.

**For one question only:** while the switch is off, a check box under the question field (**Ask** tab) allows it for the question you are asking. It is empty again afterwards, and the log says of that question that the other files could be read.

## Good to know
- **Open…** also takes the project's file and opens its first file.
- A document is found to be part of a project when a project file in its folder, or up to three folders above, lists it.
- The project's settings are kept in the editor's folder under `projects/project-<id>/`. The id is in the project's file, so renaming the file or moving the folder on the same computer keeps them.
- **A copy of a project is a project of its own.** Duplicate the folder as a start for the next book, and the copy gets the experts, background files, sources and AI settings as they were when you first open it; the editor says so once. From then on a change in one changes nothing in the other. Nothing is written into the project's file for it.
- Nothing in a manuscript is changed by any of this.

**See also:** [[Plan and progress|Plan-and-progress]] · [[Exporting to PDF and Word|Exporting-to-PDF-and-Word]] · [[Disclosure|Disclosure]]

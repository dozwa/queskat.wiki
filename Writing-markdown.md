> **TL;DR**
> - Markdown is **plain text with a few marks**: `#` for a heading, `**bold**`, `- ` for a list.
> - You don't have to learn it: the **buttons above the text** write the marks for you.
> - The text is shown **much as the export will set it**; where the cursor is, the marks stay visible. **Source** (in the footer) shows every mark.
> - **How markdown works** (top right of the button row) has a cheat sheet.

![The markdown buttons](images/formatbar.png)

## The buttons

| Button | Writes | Shortcut (Mac: Cmd, else Ctrl) |
|---|---|---|
| H1 / H2 / H3 | `# Title`, `## Heading`, `### Subheading` | Cmd+Alt+1 / 2 / 3 |
| **B** | `**bold**` | Cmd+B |
| *I* | `*italic*` | Cmd+I |
| List | `- item` | Cmd+Shift+8 |
| Numbered list | `1. item` | Cmd+Shift+7 |
| Quotation | `> quoted text` | Cmd+Shift+9 |
| Link | `[text](https://address)` | Cmd+K |
| Picture | `![description](file.png)` | – |
| Table | `\| Column \| Column \|` | – |
| `[@]` Citation | `[@key]` → [Sources and citations](Sources-and-citations) | Cmd+Shift+K |
| a¹ Footnote | `^[note]` | Cmd+Alt+F |

Select text first and the button puts the marks around it. With nothing selected it writes an example for you to type over.

![The cheat sheet "How markdown works"](images/markdown-help.png)

## The view switches in the footer

![The footer](images/footer.png)

| Switch | What it does |
|---|---|
| **Markdown buttons** | Shows or hides the button row |
| **Line numbers** | Numbers the lines. Useful because the AI's answers name lines ("line 14") |
| **Source** | Shows the text exactly as saved, with every mark |
| **Export hints** | Underlines the places the export reads differently (see below). Off: no underlines; the count stays in the status bar |
| **Calm** | Hides the explanations around the controls. Warnings stay |

## Find and replace
**Cmd/Ctrl+F** opens a bar over the text. Every match is marked and the bar says which of how many is selected. **Enter** / **Shift+Enter** go on and back (Cmd/Ctrl+G from the text), **Escape** closes it. Options: upper and lower case, whole words, regular expressions. **Replace all** is one step to undo.

## Pictures
- **Picture** lets you choose a file (PNG, JPEG, GIF, SVG, WebP or PDF) and writes its path as seen from your document.
- A picture outside the document's folder can be **copied into `images/`** beside the document (you can name that folder, e.g. `figures`), or named where it is. The picture itself is never moved or changed.
- The size follows the path: `![description](images/plot.png){width=60%}` is the share of the text's width in the export. Leave the braces out for the full width.
- You can also **drop** a picture on the text, or **paste** one (a screenshot): a pasted picture is saved as `picture-<date>.png` in the pictures folder.

## Comment out
**Comment out** puts `<!-- -->` around the selection or the line: a sentence you are unsure about, a note to yourself. It stays in the file but is not counted, not exported and skipped by live review. When you ask the AI, it reads comments too, and the log records that.

## Outline (from 0.3.2)
**Outline** in the top bar (Cmd/Ctrl+Shift+O) lists the document's headings by their levels and marks the section the cursor is in. Click a heading to go there. Only headings that begin with `#` are listed, not those underlined with `===` or `---`.

## Words and characters
The top bar counts words and characters (with spaces; a click shows the count without). Front matter, code, comments, citation keys and marks are not counted. **Select text** and the bar counts the selection instead: that is how you check an abstract against its limit.

## How the text is shown
The view sets the text much as the PDF or Word file will:
- a **picture** on a paragraph of its own is shown as a picture, at the width you gave, with its description as a caption;
- a **table** is drawn as a table;
- **citations** and **footnotes** are marked;
- a **numbered list** is numbered as the export numbers it;
- a **comment** is only a small hint, because it does not reach the export.

In the paragraph the cursor is in, the markdown stays as you wrote it. Lines you break inside a paragraph stay as lines; to see them run together as the export sets them, switch on **Show the lines of a paragraph run together** in Settings… → Text and look.

It is an approximation: page breaks, the template's typefaces and where figures end up are not shown. **Preview** in the export dialog shows the real thing.

## Where the export reads differently
The editor's view is more lenient than the export (a list right under a line of text, single line breaks). Such places are **underlined with a dashed line** and counted in the status bar. A click on the count lists them with what to write; where an empty line mends it, a button puts it in.

- A text written **one sentence to a line** is not marked: where each line ends a sentence, the export running the lines together is what you want.
- If you break lines inside a paragraph on purpose, switch off **Show line breaks inside a paragraph as an export hint** in Settings… → Text and look. Those lines are then neither underlined nor counted.
- **Export hints** in the footer switches the underlines off altogether. The count stays as a quiet hint, and the export dialog no longer warns.

## Good to know
- **New paragraph = an empty line.** A single line break does not start a new paragraph.
- **Front matter:** a block at the very top between two `---` lines. The export reads the title, author and bibliography from it:
  ```
  ---
  title: Walking breaks
  bibliography: refs.bib
  ---
  ```
- The line between text and side panel can be dragged; a double-click puts it back.
- More: [Markdown in 60 seconds](https://commonmark.org/help/) · [Everything the export understands (pandoc)](https://pandoc.org/MANUAL.html)

**See also:** [[Exporting to PDF and Word|Exporting-to-PDF-and-Word]] · [[Keyboard shortcuts|Keyboard-shortcuts]]

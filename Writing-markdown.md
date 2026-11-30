> **TL;DR**
> - Markdown is **plain text with a few marks**: `#` for a heading, `**bold**`, `- ` for a list.
> - You don't have to learn it: the **buttons above the text** write the marks for you.
> - The text is styled while you type. **Source** (in the footer) shows every mark.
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
| **Calm** | Hides the explanations around the controls. Warnings stay |

## Find and replace *(from the next alpha on)*
**Cmd/Ctrl+F** opens a bar over the text. Every match is marked and the bar says which of how many is selected. **Enter** / **Shift+Enter** go on and back (Cmd/Ctrl+G from the text), **Escape** closes it. Options: upper and lower case, whole words, regular expressions. **Replace all** is one step to undo.

## Pictures *(from the next alpha on)*
- **Picture** lets you choose a file (PNG, JPEG, GIF, SVG, WebP or PDF) and writes its path as seen from your document.
- A picture outside the document's folder can be **copied into `images/`** beside the document (you can name that folder, e.g. `figures`), or named where it is. The picture itself is never moved or changed.
- The size follows the path: `![description](images/plot.png){width=60%}` is the share of the text's width in the export. Leave the braces out for the full width.
- You can also **drop** a picture on the text, or **paste** one (a screenshot): a pasted picture is saved as `picture-<date>.png` in the pictures folder.

## Comment out *(from the next alpha on)*
**Comment out** puts `<!-- -->` around the selection or the line: a sentence you are unsure about, a note to yourself. It stays in the file but is not counted, not exported and skipped by live review. When you ask the AI, it reads comments too, and the log records that.

## Words and characters *(from the next alpha on)*
The top bar counts words and characters (with spaces; a click shows the count without). Front matter, code, comments, citation keys and marks are not counted. **Select text** and the bar counts the selection instead: that is how you check an abstract against its limit.

## Where the export reads differently *(from the next alpha on)*
The editor's view is more lenient than the export (a list right under a line of text, single line breaks). Such places are **underlined with a dashed line** and counted in the status bar. A click on the count lists them with what to write; where an empty line mends it, a button puts it in.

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

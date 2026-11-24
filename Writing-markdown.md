# Writing markdown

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
| `[@]` Citation | `[@key]` → [[Sources and citations|Sources-and-citations]] | Cmd+Shift+K |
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

## Good to know
- **New paragraph = an empty line.** A single line break does not start a new paragraph.
- **Front matter:** a block at the very top between two `---` lines. The export reads the title, author and bibliography from it:
  ```
  ---
  title: Walking breaks
  bibliography: refs.bib
  ---
  ```
- Pictures: the image file lies next to your document.
- More: [Markdown in 60 seconds](https://commonmark.org/help/) · [Everything the export understands (pandoc)](https://pandoc.org/MANUAL.html)

**See also:** [[Exporting to PDF and Word|Exporting-to-PDF-and-Word]] · [[Keyboard shortcuts|Keyboard-shortcuts]]

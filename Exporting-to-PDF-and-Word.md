> **TL;DR**
> - Click **Export…** (Cmd/Ctrl+E). Choose **PDF** or **Word**, then **Export**.
> - Citations like `[@smith2020]` become a proper reference list.
> - Everything needed comes with the editor. Nothing to install.
> - Your document itself is not changed.

> **LaTeX:** a LaTeX document (`.tex`) is not exported here. Its PDF is built by the LaTeX on your computer → [[Writing LaTeX|Writing-LaTeX#building-the-pdf]].

![The export dialog](images/export.png)

## Step by step
1. Click **Export…** in the top bar.
2. **Format:** PDF or Word.
3. For a PDF: choose the **Paper** (A4 or Letter) and **Typeset with** (Typst comes with the editor).
4. Click **Export**.
5. The editor tells you where the file was written and how many references it found.

## Where do the references come from?
1. From your **Zotero** library by citekey (needs Zotero running with Better BibTeX).
2. Then from your **bibliography files**.

Keys found nowhere are listed after the export and stay in the text as you typed them.

## The list of references
It stands at the end of the export. From 0.3.3 it has a heading: **References**, or **Literaturverzeichnis** when the manuscript's language is German ([[Settings… → Language|Languages]]).

Want it otherwise? The editor adds nothing when you have seen to it yourself:
- **Your own heading:** end the text with it, for example `# Sources`. The list follows under it.
- **Another place:** put `::: {#refs}` and `:::` on two lines where the list should stand.
- **Another title, or no list:** set `reference-section-title: Works cited` or `suppress-bibliography: true` in the front matter.

## Make it yours

| What | How |
|---|---|
| **Reference style** (APA, Vancouver…) | Sources tab → **Choose a style file** → [Sources and citations](Sources-and-citations) |
| **Title, author** | Front matter at the top of your document: `title:` and `author:` |
| **Your own LaTeX** | If a LaTeX (TeX Live, MacTeX, MiKTeX…) is installed, choose it under **Typeset with**. The editor remembers it |
| **Where exports go** | Settings… → Files → **Folder for exports to PDF and Word**. Without it, exports land next to your document |

## Type and layout
Under **Type and layout** in the export dialog you set what a faculty or a call for papers prescribes:
- typeface of text, headings and code, and the size (9 to 14 pt);
- margins, for all four sides or each side, and two-sided pages;
- line spacing, one or two columns, indented paragraphs, ragged right, numbered headings;
- page numbers: none, bottom middle, bottom or top outer, none on the first page.

What you leave at **Standard** is as pandoc has it. The choice is kept per document. What your front matter sets (`fontsize`, `geometry`, `mainfont`, …) comes first, and the dialog says which.

| You want to… | Do this |
|---|---|
| See it before exporting | **Preview** opens a temporary PDF or Word file |
| Reuse a layout | **Keep this layout…**, then **Kept layouts** in any document. Pass it on as a file; **From a file…** takes one in |
| Use your faculty's Word template | **Choose a Word template…**: typefaces, page, header and footer come from it |

- A typeface this computer lacks is named in the dialog. Typst then uses another one; LaTeX stops.
- With LaTeX, a typeface by name needs XeLaTeX or LuaLaTeX; sizes other than 10/11/12 pt need KOMA-Script.
- A **Word file** gets the same layout written into its styles, so you can go on changing it in Word.

## Good to know
- **Export hints:** places where the export will read your markdown differently from the view are underlined and counted in the status bar. They do not stop the export. Switching **Export hints** off in the footer also stops the export dialog from warning. → [Writing markdown](Writing-markdown#where-the-export-reads-differently)
- The installer brings pandoc and Typst along (about 60 MB more download). Their licences: `src-tauri/tools/` in the repository.
- The PDF has its own typeface. The font you see while writing is only for writing.
- If you see *"Zotero with Better BibTeX is not running"*: references come from your bibliography files only. Start Zotero and export again.

**See also:** [[Writing markdown|Writing-markdown]] · [[Troubleshooting|Troubleshooting-and-bug-reports]]

# Exporting to PDF and Word

> **TL;DR**
> - Click **Export…** (Cmd/Ctrl+E). Choose **PDF** or **Word**, then **Export**.
> - Citations like `[@smith2020]` become a proper reference list.
> - Everything needed comes with the editor. Nothing to install.
> - Your document itself is not changed.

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

## Make it yours

| What | How |
|---|---|
| **Reference style** (APA, Vancouver…) | Sources tab → **Choose a style file** → [[Sources and citations|Sources-and-citations]] |
| **Title, author** | Front matter at the top of your document: `title:` and `author:` |
| **Your own LaTeX** | If a LaTeX (TeX Live, MacTeX, MiKTeX…) is installed, choose it under **Typeset with**. The editor remembers it |
| **Where exports go** | Settings… → Files → **Folder for exports to PDF and Word**. Without it, exports land next to your document |

## Good to know
- **Word files:** page size, fonts and styles are set in Word afterwards.
- The PDF has its own typeface. The font you see while writing is only for writing.
- If you see *"Zotero with Better BibTeX is not running"*: references come from your bibliography files only. Start Zotero and export again.

**See also:** [[Writing markdown|Writing-markdown]] · [[Troubleshooting|Troubleshooting-and-bug-reports]]

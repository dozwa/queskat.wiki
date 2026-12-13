> **TL;DR**
> - Cite with a key in square brackets: `[@smith2020]`. The **Citation** button writes it.
> - Use **Zotero** (with Better BibTeX), or a bibliography file (BibTeX, CSL JSON, RIS, PubMed).
> - Type `[@` and the editor proposes your keys (from 0.3.2).
> - The **Sources** tab (Cmd/Ctrl+5) finds references and puts in the key with **Cite**.
> - **Check the references** looks up every DOI at Crossref. No AI involved.

![The Sources tab](images/sources.png)

## Your bibliography
Two ways, and you can combine them:
- **Name it in the document's front matter:** `bibliography: refs.bib`
- **Add it in the Sources tab:** click **Add a bibliography file**.

The editor reads these files and **never changes them**. It also names keys your text cites that no file holds.

## Find and cite
1. Put the cursor where the citation should go.
2. In **Find a reference**, type a title, author or year and click **Search**.
3. With Zotero running, it searches your Zotero library. Otherwise it searches your bibliography files.
4. Click **Cite** next to the hit. `[@key]` appears in your text.

Citation forms: `[@smith2020]` · `[@smith2020, p. 12]` · `[@smith2020; @lee2019]`

## Keys proposed while you type (from 0.3.2)
Type `[@` and the first letters of a key, an author or a word of the title. A list at the cursor shows the keys that fit, each with its authors, year and title.

- **Arrow keys** choose, **Enter** writes the key, **Esc** closes the list.
- The sources of your document's own bibliography files come first, then those of Zotero (if it runs, with Better BibTeX).
- In LaTeX the list comes inside `\cite{…}` and its natbib and biblatex forms, also after a comma.
- Nothing is proposed elsewhere: an `@` in an e-mail address brings no list.

## Check the references
Click **Check … references**. Each reference gets a verdict:

![The result of a reference check](images/reference-check.png)

| Verdict | Meaning |
|---|---|
| DOI and title agree | Fine |
| the DOI belongs to something else | Wrong DOI: look at it |
| Crossref does not know this DOI | Typo or invented DOI? |
| no DOI | Looked up by title instead. A DOI found that way is only a **suggestion** |
| could not be checked | No connection, try again |

## Make it yours: the reference style
Without a choice, the export uses **Chicago author-date**. For APA, Vancouver or your journal:
1. Download a `.csl` file from [zotero.org/styles](https://www.zotero.org/styles).
2. Sources tab → **Choose a style file**.

Or name it in the front matter: `csl: apa.csl`.

## Good to know
- **Zotero:** install the free [Better BibTeX](https://retorque.re/zotero-better-bibtex/) add-on. It gives every item a citekey.
- The reference check sends only each reference's DOI (or title, first author and year) to crossref.org. **Nothing of your text.**
- The AI can search your bibliography files, but not Zotero or the web, and it cannot change a reference.

**See also:** [[Exporting to PDF and Word|Exporting-to-PDF-and-Word]]

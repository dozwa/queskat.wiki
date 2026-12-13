> **TL;DR**
> - A file that ends in **`.tex`** opens as the LaTeX document it is. Nothing is turned into markdown, and a save changes only the lines you changed.
> - The AI, the experts, live review, the log, the plan and the disclosure work as they do on markdown.
> - **Build PDF…** builds the PDF with the **LaTeX on your computer**. The editor brings no LaTeX along and changes nothing about yours.
> - A document of **several files** (`\input`, `\include`) is read as one document.
> - **New…** makes a LaTeX document or a whole LaTeX project. The first time, the editor looks whether **LaTeX is installed** and says so if not.
> - **Hints** in the text show what does not match or leads nowhere, before LaTeX is run.

New in alpha 0.2.3. The "New…" dialog, the look for LaTeX, the hints and "How LaTeX works" came with 0.2.6.


## Opening and writing

Open a `.tex` file as you open any document, or click **New…** and choose **LaTeX document** or **LaTeX project**.

| You choose | You get |
|---|---|
| **LaTeX document** | One `.tex` file with the class `article`, your writing language (babel), title and authors if you gave them, and a first section |
| **LaTeX project** | A folder of its own with `main.tex`, one file per chapter in `chapters/` (taken in with `\input`) and, if you cite, `references.bib` |

The dialog asks for the title, the authors, for a project its class (article, report, book) and the names of its chapters, and how you cite: not yet, BibTeX with natbib, or biblatex with Biber. Nothing that is there already is written over.

- The source is shown as it is. Commands, comments and mathematics are set back a little, so that the prose stands out.
- You can go on working on the same file in Overleaf, in another editor or with co-authors: the editor never reflows or reformats it, and it keeps the file's line endings.
- If the file is changed outside the editor while it is open, the editor loads it again, or lets you choose when you have unsaved changes.

## Is LaTeX installed?

When you open or begin your first LaTeX document, the editor looks for LaTeX on your computer and starts it once to see that it runs.

- **It works:** nothing is shown.
- **None is found, or the one found does not start:** the dialog **LaTeX on this computer** opens. It names the LaTeX that is usual on your system (MacTeX, MiKTeX, TeX Live) with the way to its page; Tectonic, a small one, is behind **More**. Install it, then click **Check again**. The editor downloads and installs nothing itself.
- **LaTeX is installed but not found:** click **Choose folder…** and choose the folder that holds `pdflatex`, or the folder of the whole installation. A folder without a LaTeX is refused.

You can go on writing without LaTeX; only the PDF cannot be built here. The dialog opens by itself once. Later you find it under **Build PDF… → LaTeX on this computer…**.

## The buttons

**LaTeX buttons** (in the footer) shows a row of buttons above the text. Each tooltip says what the button writes.

| Button | Writes |
|---|---|
| H1 / H2 / H3 | `\section{…}`, `\subsection{…}`, `\subsubsection{…}` |
| **B** / *I* | `\textbf{…}`, `\emph{…}` |
| List / Numbered list | `itemize`, `enumerate` with `\item` |
| Quotation | a `quote` environment around the selected lines |
| Picture | a `figure` with `\includegraphics`, a caption and a label |
| Table | a `table` with `tabular`, a caption and a label to rename |
| `\c` Citation | `\cite{key}` → [[Sources and citations|Sources-and-citations]] |
| a¹ Footnote | `\footnote{…}` |
| Comment out | `% ` before each selected line |

Select text first and the button puts the command around it. A second press takes it off again.

**How LaTeX works**, at the right of the row, explains the commands worth knowing (the frame of the file, headings, lists, pictures, tables, labels and references, citations, formulas) and leads to two guides in your browser.

> Until 0.2.5 there were two heading buttons, and the second wrote `\section`. Now the three buttons and their shortcuts are the three levels, as in markdown.

## Hints in the text

The editor reads the file while you write and underlines what LaTeX would stumble over. The footer counts them (**3 hints on the LaTeX**); a click lists them with their lines.

| Hint | What it means |
|---|---|
| A brace is never closed, or closes nothing | `{` and `}` do not match |
| `\begin{…}` has no `\end{…}`, or the reverse | An environment is left open or ended twice |
| A label is given twice | Also when the other one is in another file of the document |
| No `\label{…}` was found | A `\ref` leads nowhere: LaTeX sets "??" |
| A key is in no bibliography file | A `\cite` leads nowhere: LaTeX sets "?" |
| A file or picture is not there | `\input`, `\include` or `\includegraphics` names something missing |

- The hints know the **whole document**: the labels of the other files, the bibliography the main file names.
- **ChkTeX**, a checker that comes with TeX Live and MiKTeX, adds its remarks on style and typography where it is installed. They are in English and named as ChkTeX's. Switch them off under **Settings… → Text and look**.
- **LaTeX hints** in the footer switches the underlines off; the count stays.
- LaTeX itself has the last word. Formulas are not checked, and a document that makes labels with commands of its own can get a hint where LaTeX is content.

## Pictures

Use the **Picture** button, paste a picture from the clipboard, or drop files on the window.

- The editor writes a figure with `\includegraphics[width=0.6\linewidth]{…}`, a caption to type over and a label made of the file's name (`fig:plot`).
- The path is the way **from the main file's folder**, since LaTeX looks for pictures there. A picture from elsewhere can be copied into the pictures' folder beside the main file.
- LaTeX sets **PNG, JPEG and PDF**. Another kind (GIF, SVG, WebP) is refused: save it as one of the three first.
- `\includegraphics` needs the **graphicx** package. If your document does not load it, the editor says so and offers to add `\usepackage{graphicx}` to the preamble. In a chapter it names the main file to add it to.

## Words, headings and sources

- **Words** are counted the way `texcount` counts them, and with it Overleaf: headings, captions and footnotes count; the preamble, comments, mathematics, keys and commands do not.
- **Headings** are `\section` and its kin. The count in detail lists the sections with their words, and **Outline** in the top bar (Cmd/Ctrl+Shift+O, from 0.3.2) lists them to click.
- **Keys are proposed** while you type one inside `\cite{…}` and its natbib and biblatex forms (from 0.3.2) → [[Sources and citations|Sources-and-citations]].
- The **Sources** tab reads `\cite` and its natbib and biblatex forms, the files named by `\bibliography` and `\addbibresource`, and the entries of a `thebibliography`. A source is cited with `\cite{key}`.
- The reference style is the one your document names itself. There is nothing to choose in the editor.

## Documents of several files

A thesis with a main file and chapters is read as one document.

- The **main file** is the one with `\documentclass`. A chapter finds it by the line `% !TEX root = ../main.tex`, by the `subfiles` class, or because a file with a class in its folder or the two folders above takes it in with `\input`, `\include` or `\subfile`.
- In a chapter, the **Sources** tab reads the bibliography the main file names.
- The count in detail names the **words of the whole document**, all files together.
- **Build PDF…** in a chapter builds the whole document.
- A file that is taken in and is not there is named.

To see every file's words and plan side by side, or to let the AI read the other chapters, make a [[project|Projects-of-several-files]] of the files.

## Building the PDF

1. Click **Build PDF…** in the top bar (where a markdown document has **Export…**).
2. **Typeset with:** leave it at what the document asks for, or choose an engine found on your computer (pdfLaTeX, XeLaTeX, LuaLaTeX, Tectonic).
3. Click **Build**. The document is saved first, since LaTeX reads the file.

The PDF lies beside the main file, under its name. The dialog names the pages, opens the PDF or shows it in its folder, and opens LaTeX's own record of the build.

| What | How it is decided |
|---|---|
| **The engine** | The one a line `% !TEX program = xelatex` names; XeLaTeX or LuaLaTeX when a package needs one (`fontspec`, `polyglossia`…); else pdfLaTeX |
| **How it is run** | With `latexmk` where it is installed, which runs LaTeX as often as needed and BibTeX or Biber for the references. Otherwise the editor runs these itself |
| **A `latexmkrc` in the folder** | Decides, unless you choose an engine in the dialog |

**When something is off**

- **Citations set as "?"** and **references set as "??"** are listed after the build, by key and label.
- **LaTeX stopped:** the dialog says where: the file, the line and LaTeX's message.
- **A package is missing:** the dialog names it and how to install it (`tlmgr install …` for TeX Live and MacTeX, the MiKTeX Console for MiKTeX).
- **A build that does not end** can be stopped with **Stop**.

**What the editor does not do**

- It brings **no LaTeX** along. Without TeX Live, MacTeX, MiKTeX or Tectonic on your computer, the dialog says so; Overleaf builds the document as before.
- It **installs no package** and writes no setting of your LaTeX.
- It fetches and sends nothing itself. Tectonic and MiKTeX fetch a missing package from their own servers, as they do in a terminal.
- A LaTeX document is **not exported to Word**.

The files LaTeX makes while building (`.aux`, `.log` and others) lie beside the main file, as with any build of your own.

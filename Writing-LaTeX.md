> **On `dev`, in no release yet.** Alpha 0.2.2 does not open `.tex` files. This page describes what the branch `dev` holds and what comes with the next alpha; until then you have it only if you build the editor yourself.

> **TL;DR**
> - A file that ends in **`.tex`** opens as the LaTeX document it is. Nothing is turned into markdown, and a save changes only the lines you changed.
> - The AI, the experts, live review, the log, the plan and the disclosure work as they do on markdown.
> - **Build PDF…** builds the PDF with the **LaTeX on your computer**. The editor brings no LaTeX along and changes nothing about yours.
> - A document of **several files** (`\input`, `\include`) is read as one document.

## Opening and writing

Open a `.tex` file as you open any document, or make a new one whose name ends in `.tex`: it starts with the few lines LaTeX needs.

- The source is shown as it is. Commands, comments and mathematics are set back a little, so that the prose stands out.
- You can go on working on the same file in Overleaf, in another editor or with co-authors: the editor never reflows or reformats it, and it keeps the file's line endings.
- If the file is changed outside the editor while it is open, the editor loads it again, or lets you choose when you have unsaved changes.

## The buttons

**LaTeX buttons** (in the footer) shows a row of buttons above the text. Each tooltip says what the button writes.

| Button | Writes |
|---|---|
| H2 / H3 | `\section{…}`, `\subsection{…}` |
| **B** / *I* | `\textbf{…}`, `\emph{…}` |
| List / Numbered list | `itemize`, `enumerate` with `\item` |
| Picture | a `figure` with `\includegraphics`, a caption and a label |
| `\c` Citation | `\cite{key}` → [[Sources and citations|Sources-and-citations]] |
| a¹ Footnote | `\footnote{…}` |
| Comment out | `% ` before each selected line |

Select text first and the button puts the command around it. A second press takes it off again.

## Pictures

Use the **Picture** button, paste a picture from the clipboard, or drop files on the window.

- The editor writes a figure with `\includegraphics[width=0.6\linewidth]{…}`, a caption to type over and a label made of the file's name (`fig:plot`).
- The path is the way **from the main file's folder**, since LaTeX looks for pictures there. A picture from elsewhere can be copied into the pictures' folder beside the main file.
- LaTeX sets **PNG, JPEG and PDF**. Another kind (GIF, SVG, WebP) is refused: save it as one of the three first.
- `\includegraphics` needs the **graphicx** package. If your document does not load it, the editor says so and offers to add `\usepackage{graphicx}` to the preamble. In a chapter it names the main file to add it to.

## Words, headings and sources

- **Words** are counted the way `texcount` counts them, and with it Overleaf: headings, captions and footnotes count; the preamble, comments, mathematics, keys and commands do not.
- **Headings** are `\section` and its kin. The count in detail lists the sections with their words.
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

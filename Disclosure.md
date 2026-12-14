> **TL;DR**
> - Click **Disclosure…** in the top bar, then **Write the disclosure**.
> - You get a ready **register of your AI use**: what for, which model, how often, which part of the text, what you did with it.
> - **Form** chooses between the register with its tables (universities) and a **statement of a few sentences** (journals).
> - Choose **English or German** and **Markdown, LaTeX, Word or PDF**. Optionally add an appendix with every prompt.
> - The files are written **beside your document**, named after it.
> - Check it, adapt it to your institution's rules, and hand it in with your work.

![The disclosure dialog](images/disclosure.png)

## Step by step
1. Classify open answers first ([[Classifying answers|Classifying-answers]]). Unclassified ones show as *"not annotated"*.
2. Click **Disclosure…**.
3. Choose the **Form**:
   - **Register with tables, as universities ask for it**
   - **Statement of a few sentences, as journals ask for it**
4. Choose the **Language** and the **Format**: Markdown, LaTeX (for a LaTeX thesis), Word (.docx) or PDF.
5. Optional:
   - **Also write the appendix with every prompt**
   - **Include the AI's answers in the appendix**
6. Click **Write the disclosure**.
7. If the files are there already from an earlier time, the editor asks before it replaces them.
8. Use **Show in its folder**, **Open** or **Copy the text**.

## The register: what is in it

| Section | Content |
|---|---|
| Table of purposes | Purpose · tool and model · how many requests, when · what you did (used / changed / not used) · part of the text |
| Example prompts | A few of your questions per purpose |
| Text formulated by the AI | Passages from AI answers that entered your text → [AI text in your document](AI-text-in-your-document) |
| AI use outside the editor | What you stated yourself, in full → [The AI log](The-AI-log) |
| Refused write attempts | Anything the AI tried to write where it may not |
| The exchanges one by one | Every exchange: date · model · what was asked · part of the text · what you did with the answer |
| Closing note | You bear full responsibility for content, sources and wording |

A short example of the table of purposes:

| Purpose | Model | Extent | Use | Part of the text |
|---|---|---|---|---|
| Feedback and critique of own text | gemma3:4b | 1 request, 2026-12-01 | adapted: 1 | lines 40–88 (Discussion) |

### The part of the text

Universities ask which part of your text an AI exchange was about. The register names it **where the log holds it**:

| The exchange was | The part named |
|---|---|
| A review of sections or of a selection | Its lines and headings: *lines 40–88 (Discussion)* |
| A hint of the live review | The lines it looked at |
| An answer whose wording was found in your text | The line it was found at |
| The check of the plan, or an action asked of the whole document | *the whole document* |
| Any exchange in a project of several files | The file, before the rest: *method.md: lines 12–40* |
| A question you typed yourself | *not recorded* |

The editor does not guess. A typed question can be about anything, so it names no part; add it by hand where your rules ask for it. Nothing new is written to the log for this, so documents you began in an earlier version have it too.

### AI use outside the editor

What you stated about other tools ([The AI log](The-AI-log)) stands in the same overview:

- Each statement is a **row in the table of purposes**, beginning with *Outside the editor:*.
- The exchanges of a **kept chat** are listed **one by one** beside the editor's own, on their day, with the tool's name and what you did with the chat.
- A kept chat is classified as one whole, so all its exchanges show the same use.

## The statement: the short form

A journal asks for a paragraph, not a table. The statement says, from the same log:

- which models were used through the editor, when, and for which purposes;
- that the AI could not write to your manuscript;
- how many passages in the AI's wording the editor found in your text;
- what you recorded became of the answers;
- what you stated about AI use outside the editor.

It is a file of its own (`thesis.ai-statement.en.md`), so you can write both forms and they do not replace each other.

## Good to know
- The files lie **beside your document** and are named after it, for `thesis.md` in English:
  - `thesis.ai-register.en.md`: the register
  - `thesis.ai-statement.en.md`: the statement, the short form
  - `thesis.ai-prompts.en.md`: the appendix with every prompt
  - `thesis.ai-outside.en.md`: the appendix of AI use outside the editor

  German ends in `.de.…`, the other formats in `.tex`, `.docx` or `.pdf`. For a [[project of several files|Projects-of-several-files]] they lie beside the project's file.
- **Word and PDF** are made with pandoc, as the [[export|Exporting-to-PDF-and-Word]] is. Both come with the editor. If one is missing, the dialog says so; Markdown and LaTeX always work.
- In **LaTeX** the table of single exchanges runs over pages and needs `\usepackage{longtable}` in your preamble; the file says so in its first lines.
- The **disclosure language** can be preset in Settings… → Language.
- The button is greyed out (*"Nothing to disclose yet"*) until you have asked the AI at least once.
- This is a **draft for you**. Rules differ between universities, journals and funders. Read it and adapt it.

**See also:** [[The AI log|The-AI-log]] · [[Languages|Languages]]

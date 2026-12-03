> **TL;DR**
> - Click **Disclosure…** in the top bar, then **Write the disclosure**.
> - You get a ready **register of your AI use**: what for, which model, how often, what you did with it.
> - Choose **English or German** and **Markdown, LaTeX, Word or PDF**. Optionally add an appendix with every prompt.
> - The files are written **beside your document**, named after it.
> - Check it, adapt it to your institution's rules, and hand it in with your work.

![The disclosure dialog](images/disclosure.png)

## Step by step
1. Classify open answers first ([[Classifying answers|Classifying-answers]]). Unclassified ones show as *"not annotated"*.
2. Click **Disclosure…**.
3. Choose the **Language** and the **Format**: Markdown, LaTeX (for a LaTeX thesis), Word (.docx) or PDF.
4. Optional:
   - **Also write the appendix with every prompt**
   - **Include the AI's answers in the appendix**
5. Click **Write the disclosure**.
6. If the files are there already from an earlier time, the editor asks before it replaces them.
7. Use **Show in its folder**, **Open** or **Copy the text**.

## What is in it

| Section | Content |
|---|---|
| Summary table | Purpose · tool and model · how many requests, when · what you did (used / changed / not used) |
| Example prompts | A few of your questions per purpose |
| Text formulated by the AI | Passages from AI answers that entered your text → [AI text in your document](AI-text-in-your-document) |
| AI use outside the editor | What you stated yourself → [The AI log](The-AI-log) |
| Refused write attempts | Anything the AI tried to write where it may not |
| Closing note | You bear full responsibility for content, sources and wording |

A short example of the table:

| Purpose | Tool / model | Extent | Use |
|---|---|---|---|
| Feedback and critique of own text | QuesKat 0.2.2; gemma3:4b | 1 request | adapted: 1 |

## Good to know
- The files lie **beside your document** and are named after it, for `thesis.md` in English:
  - `thesis.ai-register.en.md`: the register
  - `thesis.ai-prompts.en.md`: the appendix with every prompt
  - `thesis.ai-outside.en.md`: the appendix of AI use outside the editor

  German ends in `.de.…`, the other formats in `.tex`, `.docx` or `.pdf`. For a [[project of several files|Projects-of-several-files]] they lie beside the project's file.
- **Word and PDF** are made with pandoc, as the [[export|Exporting-to-PDF-and-Word]] is. Both come with the editor. If one is missing, the dialog says so; Markdown and LaTeX always work.
- The **disclosure language** can be preset in Settings… → Language.
- The button is greyed out (*"Nothing to disclose yet"*) until you have asked the AI at least once.
- This is a **draft for you**. Rules differ between universities, journals and funders. Read it and adapt it.

**See also:** [[The AI log|The-AI-log]] · [[Languages|Languages]]

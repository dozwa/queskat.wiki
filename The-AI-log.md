> **TL;DR**
> - **Every** question to the AI and **every** answer is logged automatically.
> - The **Log** tab (Cmd/Ctrl+6) lists them, with what you did with each.
> - Used another AI tool (ChatGPT, DeepL…) outside the editor? **State AI use elsewhere…** adds it.
> - The log is the source of your [[Disclosure|Disclosure]]. You cannot delete entries, and that is on purpose.

![The Log tab](images/log.png)

## What you see in the Log tab
- A summary line: *"2 AI inputs · 0 to classify"*
- Every question and answer, newest first, with its classification ([[Classifying answers|Classifying-answers]])
- **AI text that entered your document**: see [[AI text in your document|AI-text-in-your-document]]
- **Writes the AI tried and the editor refused**: should be empty; if not, it is listed in your disclosure
- **AI use outside the editor**: your own statements

## AI use outside the editor
The editor only sees what happens inside it. Used something else for this work, such as analysis code, a translation or a figure? State it:

1. Log tab → **State AI use elsewhere…**
2. Fill in **Tool** and **What it was used for**. Everything else is optional.
3. Click **Add to the log**.

![Stating AI use outside the editor](images/outside-ai.png)

Made a mistake? Click **Correct** or **Take back**. The old line stays in the log; the disclosure shows what holds now.

## Keeping the chat itself
With a statement you can keep the chat or file it rests on: **Add a chat or file…** or **Paste a chat…** in the form.
- **ChatGPT or Claude.ai data export** (`conversations.json`) and **Claude Code transcripts** (`.jsonl`): the editor lists the conversations and keeps only those you tick, as plain text. Tool calls, files and pictures in a chat are left out and counted.
- **The log of the CoWriting plugin** (`ai-log/<month>.jsonl`) or of another QuesKat document: each session is a conversation to keep.
- **A pasted chat** from any tool: lines starting with *Prompt:* / *Answer:* (also *You:*, *ChatGPT:*, *Frage:*, *Antwort:*) become a chat; otherwise the text is kept as it is.
- **Any other file** (a PDF, a screenshot), up to 25 MB.

Everything goes to `.queskat/<file>/external/` and travels with the document. The log names each file with its size and SHA-256 checksum, which shows the file is unchanged since you kept it, not that the chat took place as it says. A kept chat can be classified like an answer (used, changed, not used, only informed). **Also write the appendix of AI use outside the editor** in the disclosure prints the chats in full. Passages from a kept chat that you paste into your text are found like the editor's own AI text. The AI you ask in the editor is not given these files.

In the [[disclosure|Disclosure]] a statement is a row in the table of purposes, and the exchanges of a kept chat are listed one by one beside the editor's own.

## Good to know
- The log is a folder next to your document: `.queskat/<your file>/ai-log/`. → [[Files and folders|Files-and-folders]]
- It stays with the document. Use **Move…** to rename or move, and the log goes along.
- The log contains your questions and the answers. Think about that before you share the folder.

**See also:** [[Disclosure|Disclosure]] · [[Privacy|Privacy-and-what-is-sent-where]]

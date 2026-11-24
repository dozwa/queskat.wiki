# Privacy: what is sent where

> **TL;DR**
> - When you **ask the AI**: your question and your document go to the AI you chose. Nothing else.
> - With **a model on your computer**: nothing leaves your computer.
> - When you **check references**: only DOIs or titles go to crossref.org. None of your text.
> - The editor sends **nothing about you or how you use it**. API keys stay in your computer's key store.

## Who gets what

| When | What | To whom |
|---|---|---|
| You ask, or an expert reviews | Your question + the document (+ briefs, background files) | The AI you set up |
| Live review is on | The paragraphs you changed | The AI you set up |
| Check the references | Each reference's DOI, or title, first author and year | crossref.org |
| Find a reference / export | Search words, citekeys | **Zotero on your own computer** |
| Anything else | Nothing | Nobody |

## The technical log
To help find bugs, the editor keeps a small **technical log** on your computer: what was used, how long it took, what failed, and the *size* of a document.

It **never** contains your text, your questions, the AI's answers, file names, addresses or keys.

- It leaves your computer **only** if you add it to a bug report yourself, and you see every line first.
- Turn it off or delete it: **Settings… → About → Technical log**.

## Usage figures
The editor can ask whether it may tell its maker that it is used: a sign of use at start, and session figures. **Only with your consent**, and it shows exactly what would be sent. In version 0.1.0 this is **switched off completely**.

## Good to know
- **API keys** are kept in your system's key store (Keychain, Credential Manager), never in a file.
- Your **AI log** contains your questions and the answers. It stays next to your document. Think about it before you share that folder.
- The editor does **not** check your text or prompts for personal data. Don't paste patient names into a question to a cloud AI.
- Full privacy statement: [PRIVACY.md](https://github.com/dozwa/cowriting-editor/blob/main/docs/PRIVACY.md) · [DATENSCHUTZ.md](https://github.com/dozwa/cowriting-editor/blob/main/docs/DATENSCHUTZ.md)

**See also:** [[Setting up the AI|Setting-up-the-AI]] · [[Files and folders|Files-and-folders]]

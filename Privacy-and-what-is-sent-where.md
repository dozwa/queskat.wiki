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
The editor can ask whether it may tell its maker that it is used: a sign of use at start, and session figures. **Only with your consent**, and it shows exactly what would be sent. In version 0.1.0 this is **switched off completely**. When it is on, each message is encrypted with a public key built into the editor and padded to a fixed length, so only the maker's server can read it.

## Updates *(from the next alpha on)*
At each start a released version reads one file on GitHub that names the newest version: a plain request to a fixed address, carrying nothing about you, your system or your documents (GitHub sees your internet address, as every server does). Switch it off under **Settings… → About**; **Check for updates…** asks at any time. Nothing is fetched by itself: **Install and restart** fetches the new version from the project's releases and installs it only if it carries the editor's signature for exactly that version. The dev app never checks.

## Terms of use *(from the next alpha on)*
At the first start the editor shows its terms of use and this privacy statement, and goes on only when you agree to the terms. It asks again when either changes. Until you agreed, it sends nothing of its own. Agreeing to the terms is not consent to usage figures; that is asked separately. Both texts: **Settings… → About**, or [TERMS.md](https://github.com/dozwa/queskat/blob/main/docs/TERMS.md) · [NUTZUNGSBEDINGUNGEN.md](https://github.com/dozwa/queskat/blob/main/docs/NUTZUNGSBEDINGUNGEN.md).

## Good to know
- **API keys** are kept in your system's key store (Keychain, Credential Manager), never in a file.
- Your **AI log** contains your questions and the answers. It stays next to your document. Think about it before you share that folder.
- The editor does **not** check your text or prompts for personal data. Don't paste patient names into a question to a cloud AI.
- Full privacy statement: [PRIVACY.md](https://github.com/dozwa/queskat/blob/main/docs/PRIVACY.md) · [DATENSCHUTZ.md](https://github.com/dozwa/queskat/blob/main/docs/DATENSCHUTZ.md)

**See also:** [[Setting up the AI|Setting-up-the-AI]] · [[Files and folders|Files-and-folders]]

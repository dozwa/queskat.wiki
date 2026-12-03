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
The editor can ask whether it may tell its maker that it is used: a sign of use at start, and session figures. **Only with your consent**, and it shows exactly what would be sent. In version 0.2.2 this is still **switched off completely**. When it is on, each message is encrypted with a public key built into the editor and padded to a fixed length, so only the maker's server can read it.

## Updates
At each start a released version reads one file on GitHub that names the newest version: a plain request to a fixed address, carrying nothing about you, your system or your documents (GitHub sees your internet address, as every server does). Switch it off under **Settings… → About → Updates**; **Check for updates…** asks at any time. When there is a newer version, the editor says so. Nothing is fetched until you click **Install and restart**: then the new version is downloaded from the project's releases on GitHub and installed only if its signature fits the key built into the editor → [Installing](Installing#updates).

The legal basis is the legitimate interest in learning of fixes (Art. 6(1)(f) GDPR); you object by switching the check off. GitHub may process your internet address in the USA, under the EU-US Data Privacy Framework. The [privacy statement](https://github.com/dozwa/queskat/blob/main/docs/PRIVACY.md) names who is responsible and how to reach him.

## Terms of use
The editor has terms of use ([TERMS.md](https://github.com/dozwa/queskat/blob/main/docs/TERMS.md) · [NUTZUNGSBEDINGUNGEN.md](https://github.com/dozwa/queskat/blob/main/docs/NUTZUNGSBEDINGUNGEN.md)) beside the privacy statement. Both are still drafts, so 0.2.2 does not ask you to agree. Once they are final, the editor shows them at its first start and goes on when you agree; agreeing is not consent to usage figures, which is asked separately.

## Good to know
- **API keys** are kept in your system's key store (Keychain, Credential Manager), never in a file.
- Your **AI log** contains your questions and the answers. It stays next to your document. Think about it before you share that folder.
- The editor does **not** check your text or prompts for personal data. Don't paste patient names into a question to a cloud AI.
- Full privacy statement: [PRIVACY.md](https://github.com/dozwa/queskat/blob/main/docs/PRIVACY.md) · [DATENSCHUTZ.md](https://github.com/dozwa/queskat/blob/main/docs/DATENSCHUTZ.md)

**See also:** [[Setting up the AI|Setting-up-the-AI]] · [[Files and folders|Files-and-folders]]

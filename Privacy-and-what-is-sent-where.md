> **TL;DR**
> - When you **ask the AI**: your question and your document go to the AI you chose. Nothing else.
> - With **a model on your computer**: nothing leaves your computer.
> - When you **check references**: only DOIs or titles go to crossref.org. None of your text.
> - The editor sends its maker **nothing about how you use it unless you agree**: it asks once, with nothing ticked. API keys stay in your computer's key store.

## Who gets what

| When | What | To whom |
|---|---|---|
| You ask, or an expert reviews | Your question + the document (+ briefs, background files) | The AI you set up |
| Live review is on | The paragraphs you changed | The AI you set up |
| Check the references | Each reference's DOI, or title, first author and year | crossref.org |
| Find a reference / a key proposed while typing / export | Search words, citekeys | **Zotero on your own computer** |
| Each start, **only if you agreed** | A random number of the installation, the version, the kind of system | The maker's server |
| Closing the editor, **only if you agreed to that too** | The same, plus minutes open, AI requests by kind of provider and model, number of documents, words added | The maker's server |
| Closing the editor, **only if you agreed to that as well** (from 0.3.1) | How often each of the editor's functions was used, by the editor's own names for them | The maker's server |
| Each start, unless switched off | A request for one file that names the newest version; nothing about you | GitHub |
| Anything else | Nothing | Nobody |

## The technical log
To help find bugs, the editor keeps a small **technical log** on your computer: what was used, how long it took, what failed, and the *size* of a document.

It **never** contains your text, your questions, the AI's answers, file names, addresses or keys.

- It leaves your computer **only** if you add it to a bug report yourself, and you see every line first.
- Turn it off or delete it: **Settings… → About → Technical log**.

## Usage figures
From version 0.3.0 the editor asks once, right after the terms of use: **May the editor say that it is used?** Nobody knows otherwise whether the work on it is worth it.

- **Three separate ticks, none set for you:** a sign of use at each start; the figures of each session when the editor closes; and, from 0.3.1, which functions of the editor are used. **Send nothing** is a full answer, and the editor does the same with a no.
- **Which functions are used** means counts: how often the markdown or LaTeX buttons, the switches of the view (such as **Calm**), the tabs and dialogs, and commands like saving, exporting or asking were used while the editor was open. The names are a fixed list built into the editor (`format:bold`, `tab:log`, `did:exportDocument`); nothing else is counted, and not when, in which order or in which document. The editor is free, and these counts show what is worth developing further.
- **Nobody can tell whose figures they are:** they carry a random number that is kept on your computer alone, and the maker's service stores no internet address and joins none with them.
- **If you answered the question in 0.3.0,** 0.3.1 asks once more for the new part. Your earlier ticks stand as you set them.
- **Show what would be sent** shows the messages exactly as they would go out. They never hold your text, your questions, the AI's answers, file names, paths or keys.
- **Change your mind** at any time under **Settings… → About → Usage figures**. Taking a tick away withdraws that consent; with all of them gone, the installation's number is deleted from your computer.
- **To have figures deleted** that were already sent, write to the address in the privacy statement and name the installation's number (About shows it while a consent stands).

Where they go: each message is encrypted on your computer for the maker's server and padded to a fixed length. It travels through Cloudflare's network, which sees your internet address like every server does but cannot read the message, to a server at Hetzner in Germany. The service there keeps no internet address and no time of day. Figures are kept for 365 days; encrypted backups hold them up to 14 days longer. The [privacy statement](https://github.com/dozwa/queskat/blob/main/docs/PRIVACY.md) has the details.

## Updates
At each start a released version reads one file on GitHub that names the newest version: a plain request to a fixed address, carrying nothing about you, your system or your documents (GitHub sees your internet address, as every server does). Switch it off under **Settings… → About → Updates**; **Check for updates…** asks at any time. When there is a newer version, the editor says so. Nothing is fetched until you click **Install and restart**: then the new version is downloaded from the project's releases on GitHub and installed only if its signature fits the key built into the editor → [Installing](Installing#updates).

The legal basis is the legitimate interest in learning of fixes (Art. 6(1)(f) GDPR); you object by switching the check off. GitHub may process your internet address in the USA, under the EU-US Data Privacy Framework. The [privacy statement](https://github.com/dozwa/queskat/blob/main/docs/PRIVACY.md) names who is responsible and how to reach him.

## Terms of use
At its first start, and again when the texts change, the editor shows its terms of use and its privacy statement ([TERMS.md](https://github.com/dozwa/queskat/blob/main/docs/TERMS.md) · [NUTZUNGSBEDINGUNGEN.md](https://github.com/dozwa/queskat/blob/main/docs/NUTZUNGSBEDINGUNGEN.md)). You tick **I have read the terms of use and the privacy statement, and I agree to the terms of use** and click **Agree and go on**; **Quit the editor** closes it. In short: the editor is free and comes as it is, without warranty. Agreeing is not consent to usage figures; that is the next question, and it is separate.

## Good to know
- **API keys** are kept in your system's key store (Keychain, Credential Manager), never in a file. From 0.3.4 each key goes only to the address it was given for.
- **Encrypted on the way** (from 0.3.4): the editor sends nothing unencrypted through the internet. Only a server on your computer or in your own network can be reached without encryption, and the settings say so → [[Setting up the AI|Setting-up-the-AI#which-addresses-work-from-034]].
- **Text you have not saved yet** is kept aside on your computer while you write (from 0.3.2), in the editor's settings folder. It is sent nowhere and removed when you save → [[Files and folders|Files-and-folders]].
- Your **AI log** contains your questions and the answers. It stays next to your document. Think about it before you share that folder.
- The editor does **not** check your text or prompts for personal data. Don't paste patient names into a question to a cloud AI.
- Full privacy statement: [PRIVACY.md](https://github.com/dozwa/queskat/blob/main/docs/PRIVACY.md) · [DATENSCHUTZ.md](https://github.com/dozwa/queskat/blob/main/docs/DATENSCHUTZ.md)

**See also:** [[Setting up the AI|Setting-up-the-AI]] · [[Files and folders|Files-and-folders]]

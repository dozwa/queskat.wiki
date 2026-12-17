# QuesKat

<p align="center"><img src="images/queskat-logo.png" alt="QuesKat – Assisted Editor" width="380"></p>

> **New name.** This app was called **CoWriting Editor** up to alpha 0.1.0. QuesKat takes over
> everything an earlier version kept (it copies, never moves).

> **New in 0.3.4:** the [[disclosure|Disclosure]] names the part of the text an exchange was about and has a short form for journals; an [[API key belongs to its address|Setting-up-the-AI#your-key-belongs-to-its-address-from-034]]; the editor [[asks before git runs a repository's programs|Syncing-with-git#do-you-trust-this-repository-from-034]]; and unsaved text is offered [[even when its document cannot be opened|Files-and-folders#when-the-document-cannot-be-opened-from-034]].

> **New in 0.3.3:** an export of a [[whole project|Projects-of-several-files#the-whole-project-as-one]] begins every file on a new page, and the [[list of references|Exporting-to-PDF-and-Word#the-list-of-references]] has a heading.

> **New in 0.3.2:** text you had not saved [[survives a crash|Files-and-folders#when-the-editor-or-the-computer-stops-from-032]], **Outline** lists the document's headings to click, and [[citation keys are proposed|Sources-and-citations#keys-proposed-while-you-type-from-032]] while you type one.

> **New in 0.3.0 and 0.3.1:** at its first start the editor asks you to agree to its terms of use and, separately and freely, [[whether it may send its maker usage figures|Privacy-and-what-is-sent-where#usage-figures]]. **New in 0.2.6:** "New…" begins a [[LaTeX document or project|Writing-LaTeX]], the editor looks for LaTeX on your computer and shows hints on a LaTeX text.

> **Since 0.2.3:** [[LaTeX documents|Writing-LaTeX]] (`.tex`) open as they are and their PDF is built by the LaTeX on your computer, a document in a git repository is [[committed, pulled and pushed|Syncing-with-git]] from the editor, the experts answer with [[reports of single points|Reports-of-the-experts]] that you classify one by one, and a review can cover [a part of the document](Reports-of-the-experts#reviewing-a-part-of-the-document).

> **TL;DR**
> - A writing app for researchers. **You write. The AI reads along and comments.**
> - The AI gives feedback, asks questions and explains. It **cannot change your text**.
> - Everything it says is written to a log. The log becomes your **disclosure of AI use**.
> - New here? Go to [[Installing|Installing]], then [[First steps|First-steps]].

![The editor (some screenshots still show the old name, CoWriting Editor) with a document and an AI answer](images/window-parts.png)

## How it works

```mermaid
flowchart LR
    A["✍️ You write"] --> B["💬 You ask the AI"]
    B --> C["📝 You say what you did<br/>with the answer"]
    C --> D["📄 One click:<br/>your disclosure"]
    C --> A
```

## What do you want to do?

| I want to… | Go to |
|---|---|
| Install the editor | [Installing](Installing) |
| Connect an AI (Claude, a model on my computer…) | [Setting up the AI](Setting-up-the-AI) |
| Find my way around the window | [First steps](First-steps) |
| Get feedback on my text | [Asking the AI](Asking-the-AI) |
| Have expert reviewers look at it | [Experts](Experts) |
| Get hints while I write | [Live review](Live-review) |
| Keep track of words, sections and deadline | [Plan and progress](Plan-and-progress) |
| Cite and check references | [Sources and citations](Sources-and-citations) |
| Make a PDF or Word file | [Exporting to PDF and Word](Exporting-to-PDF-and-Word) |
| State my AI use for a thesis or paper | [Disclosure](Disclosure) |
| Make the experts fit my field | [Briefing the experts](Briefing-the-experts), [Your own experts](Your-own-experts) |
| Change the look, language or keys | [Settings](Settings) |

## Three promises

1. **Your text is yours.** The AI has no way to write into your document. Only you can.
2. **Nothing is hidden.** Every question and every answer is logged in a folder next to your document.
3. **Honest disclosure.** The editor writes the statement of your AI use from that log.

> [!NOTE]
> This is an **alpha** (version 0.3.4): an early version. Things can be missing or break. Keep copies of what matters, and [[report bugs|Troubleshooting-and-bug-reports]].

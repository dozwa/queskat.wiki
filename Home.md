# QuesKat

<p align="center"><img src="images/queskat-logo.png" alt="QuesKat – Assisted Editor" width="380"></p>

> **New name.** This app was called **CoWriting Editor** up to alpha 0.1.0. QuesKat takes over
> everything an earlier version kept (it copies, never moves).

> **New in 0.2.2:** QuesKat [updates itself](Installing#updates) from now on (0.2.1 is updated by hand once), the [[disclosure|Disclosure]] lies beside your document and can be a Word file or a PDF, the view sets the text [more as the export will](Writing-markdown#how-the-text-is-shown), and closing with unsaved changes asks first.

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
> This is an **alpha** (version 0.2.2): an early version. Things can be missing or break. Keep copies of what matters, and [[report bugs|Troubleshooting-and-bug-reports]].

> **TL;DR**
> - Your document is a normal `.md` file. **The editor never writes anything else into it.**
> - The AI log lives in a hidden folder **`.queskat`** next to your document.
> - Rename or move with **Move…** in the editor, and the log goes along.
> - To back up: copy your document **together with** its `.queskat` folder.

## What lies where

```
My thesis/
├── thesis.md                ← your text
├── refs.bib                 ← your bibliography (if you have one)
└── .queskat/              ← hidden
    └── thesis.md/
        ├── ai-log/          ← every question and answer
        ├── snapshots/       ← your document as it was at each question
        └── notes/           ← the only place the AI may write
```

A project made with **New…** lies in a folder of its own:

```
My thesis/                       My thesis/
├── My thesis.queskat.json       ├── main.tex
└── chapters/                    ├── references.bib
    ├── 01-introduction.md       └── chapters/
    └── 02-method.md                 ├── 01-introduction.tex
                                     └── 02-method.tex
   (markdown project)               (LaTeX project)
```

The [[disclosure|Disclosure]] is not in the hidden folder: it is written beside your document (`thesis.ai-register.en.md` and so on).

Up to alpha 0.1.0 (CoWriting Editor) the folder was called `.cowriting`; QuesKat copies it to `.queskat` the first time it opens the document, and changes nothing in the old one. The folder can also hold `external/` (chats and files kept with a statement of outside AI use), `states/` (saved states, see [[Going back to a saved state|Going-back-to-a-saved-state]]) and `marks.json` (hints you ticked off). A picture you copy in goes to `images/` beside the document.

The folder appears the first time you ask the AI. Your **experts, briefs, plan and linked files** are kept in the editor's own settings folder (see Settings… → About), one folder per document.

## Seeing hidden folders
- **Mac Finder:** press **Cmd+Shift+.** (dot)
- **Windows Explorer:** View → Show → **Hidden items**

## Rename or move a document

| How | What happens |
|---|---|
| **Move…** in the editor | Document and log move together. Best way. |
| Moving the whole folder (with `.queskat`) | Fine. Everything follows. |
| Renaming the file outside the editor, same folder | When you open it, the editor asks: *"Is this that document, renamed?"* Click **Yes, continue its log**. |
| Moving only the file to another folder | When you open it, the editor names the folder where its log was left and asks: *"Is this that document, moved here?"* Click **Yes, continue its log**, and the log and the project's settings come along. This works on the computer you last worked on, for the folders the editor remembers (the last 200); otherwise move `.queskat/<name>/` along by hand. |

The editor **never** attaches a log by itself. It always asks.

**Move…** cannot change only upper and lower case in a name (`thesis.md` to `Thesis.md`) on a Mac or on Windows: for the computer that is the same file. Close the document, rename it in the Finder or Explorer, and open it again.

## Closing with unsaved changes
Closing the window or quitting (also with **Cmd+Q**) while the text has unsaved changes asks first: **Save**, **Don't save** or **Cancel**.

## When the editor or the computer stops (from 0.3.2)
While a document has unsaved changes, the editor keeps its text aside every five seconds: on your computer only, in the editor's own settings folder, never beside the document.

If the editor or the computer stops before you save, a red band says so the next time you open the document. What you see then is the file as it was last saved.

- **Compare…** shows what taking the text back would change.
- **Take it back** puts the unsaved text into the window. The file stays as it is until you save.
- **Drop it** removes the kept text. It cannot be brought back.

The kept text is removed when you save, and when you close and choose **Don't save**.

The same happens when a **save is cut off halfway**, by a crash, a power cut or a full disk (from 0.3.4): the whole text was kept aside first and is offered the next time.

### When the document cannot be opened (from 0.3.4)
Sometimes the file itself is the problem: its drive is not connected, its folder was moved, or another program wrote it in a form the editor cannot read. If unsaved text is kept for it, the editor says so below the error.

- **Save it as a file…** writes the kept text to a new file and opens it. The old file is not touched.
- **Dismiss** hides the message. The text stays kept, and is offered again when you open the document.

The new file begins an AI log of its own. The earlier log stays with the old document, so keep that folder for your disclosure.

## Good to know
- **Back up** the `.queskat` folder. Without it your disclosure cannot be rebuilt.
- **Git or cloud folders:** the log contains your questions and the AI's answers. Decide whether you want that shared. In a git repository the editor asks you once → [[Syncing with git|Syncing-with-git]].
- Synced folders (Dropbox, OneDrive) can make conflict copies if you write on two computers at once.

<details>
<summary>For the technically curious</summary>

- The log is JSON Lines, one file per month: `ai-log/YYYY-MM.jsonl`. It uses the same format as the CoWriting plugin for Claude Code.
- Also in the sidecar: `doc.json` (to recognise a renamed document), `place.json`, `check.json` (last plan check), `verify.json` (last reference check), `export/references.json`.
- Per-document settings: `projects/<file>-<fingerprint>/` next to `settings.json`, with `party.md` (briefs), `party/<id>.md` (your experts), `prompts/<id>.md` (reworded experts), `scope.md` (the plan), `project.json` (linked files, per-document settings), `unsaved.txt` (text not yet saved, only while there is some), `linked/` (text read from Word and PDF files).
</details>

**See also:** [[The AI log|The-AI-log]] · [[Privacy|Privacy-and-what-is-sent-where]]

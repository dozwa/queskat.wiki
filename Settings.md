> **TL;DR**
> - **Settings…** (top right, or Cmd/Ctrl+,) has seven pages.
> - You see a look change at once. Click **Save** to keep it, **Cancel** to drop it.
> - **Only for *your-file*.md** (on three pages) makes a setting hold for one document.
> - **Everything but the AI back to standard** resets the rest.

![The look settings](images/settings-look.png)

## The seven pages

| Page | What you set | More |
|---|---|---|
| **The AI** | Provider, key, model, longest answer | [Setting up the AI](Setting-up-the-AI) |
| **Live review** | Pause, time between reviews, reviews an hour, hints from one review | [Live review](Live-review) |
| **Text and look** | Light or dark, colour schemes, an accent colour, typeface and size of your text, line length, size of buttons and panels, spelling marks, tabs of the side panel | below |
| **Files** | Start folder for documents, folder for exports, saving by itself, reopening the last document | below |
| **Language** | Four languages | [Languages](Languages) |
| **Shortcuts** | Keys for what you do often | [Keyboard shortcuts](Keyboard-shortcuts) |
| **About** | Version, **Check for updates…**, the check at start, where things are kept, what is sent, tour, feedback, technical log | [Privacy](Privacy-and-what-is-sent-where) |

## Text and look
- **Light or dark**: as the system, light or dark.
- **Colours when light** and **when dark**: a scheme for each. Light: Standard, Chalk, Mist, Sepia, Sand. Dark: Standard, Slate, Midnight, Olive, Lagoon. Each mode also has one **for colour blindness** and one of **high contrast**. A small preview beside the choice shows the scheme.
- **Accent colour**: a colour of your own for the main button of a dialog, ticks, the line under the chosen tab and the frame around what the keyboard is on. The editor draws it a little darker or lighter where it would not stand apart from the scheme's page. Blue, red, green and yellow keep what they stand for.
- **Typeface of your text**: Literata (book serif), Hanken Grotesk (sans serif), a serif of your computer, monospace, or any font installed on your computer by name.
- **Size of your text**: 13 to 28 pixels (standard 18).
- **Length of a line**: narrow (~60 letters), standard (~75) or wide (~90).
- **Size of buttons and panels**: small, standard, large, larger. Your text keeps its own size.
- **Underline spelling mistakes**.
- **Show line breaks inside a paragraph as an export hint** (on by default). Switch it off if you break lines on purpose, for example after each sentence. Those lines are then neither underlined nor counted; the other export hints stay. → [[Exporting|Exporting-to-PDF-and-Word]]
- **Show ChkTeX's remarks among the hints on a LaTeX text** (on by default). Where ChkTeX is not installed, this does nothing. The editor's own hints stay either way. → [[Writing LaTeX|Writing-LaTeX]]
- **Show the lines of a paragraph run together, as the export sets them** (off by default). With it on, the view joins the lines of a paragraph, as the PDF or Word file will.
- **Tabs of the side panel**: which tabs are in the row. As standard **Ask**, **Experts**, **Sources** and **Log**; tick **Live review**, **Plan** or **Project** to add them. A tab you untick only leaves the row: what it holds stays, and its shortcut still opens it. **Ask** is always there.

This only changes what you see while writing. The exported PDF or Word file has its own typeface.

## Files
- **Folder for documents**: where **Open…** and **New…** start.
- **Folder for exports to PDF and Word**: without it, exports go next to the document.
- **Saving**: only when you save, or by itself after 2 seconds to 10 minutes without typing.
- **Open the last document again when the editor starts**.

## About
Under **Updates**:
- **Check for updates…** opens the update dialog. → [Installing and updating](Installing#updates)
- **Ask at each start whether there is a newer version**: untick it and the editor asks GitHub nothing. → [[Privacy|Privacy-and-what-is-sent-where]]

Under **Usage figures** (from 0.3.0): the consents you gave or did not give at the first start (three from 0.3.1: a sign of use, a session's figures, which functions are used), and the installation's number while one stands. Untick and save to withdraw. → [[Privacy|Privacy-and-what-is-sent-where#usage-figures]]

## Only for one document
On **The AI**, **Live review** and **Language** you can tick **Only for *your-file*.md**. Then that document keeps its own choice, for example a local model for a confidential project and Claude for everything else.

## Good to know
- Look and shortcuts are the same for all documents.
- All settings live in one file, `settings.json`. **About** shows the folder (**Show the folder**).

<details>
<summary>For the technically curious</summary>

- The settings file is `settings.json` in the app's configuration folder. Values edited by hand are kept within the allowed ranges.
- Start the editor with `QUESKAT_SETTINGS=/some/folder` to keep settings in another folder (for trials).
- Per-document settings are kept in `projects/<file name>-<fingerprint>/` next to `settings.json`.
</details>

**See also:** [[Keyboard shortcuts|Keyboard-shortcuts]] · [[Languages|Languages]]

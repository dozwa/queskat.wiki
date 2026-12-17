> **TL;DR**
> - This is an **alpha**: expect rough edges and keep copies of your work.
> - No model has been tested for the assist-only rules yet, so all show **"untested model"**.
> - The editor only sees AI use **inside** the editor.
> - Windows and Linux builds have not yet been tried on a real computer.

## What the editor guarantees, with any model
- ✅ The AI **cannot write into your document**.
- ✅ **Every** request and answer is logged.
- ✅ The disclosure names the provider and model that answered.

## What it cannot guarantee

| Limit | What it means for you |
|---|---|
| **Untested models** | Whether a model *behaves* (declines to ghostwrite, invents no references) depends on the model. Not one is tested yet. Read answers critically. |
| **Models without tools** | Some small local models get your whole document with each question and cannot write notes. |
| **Other AI tools** | Text from ChatGPT, DeepL and the like cannot be detected. State that use yourself → [The AI log](The-AI-log). |
| **Personal data** | The editor does not check your text or questions for personal data. |
| **Claude Code** | Anthropic's terms do not clearly say whether another app may start Claude Code under a Pro or Max subscription. The editor never reads or stores the sign-in, but if you want certainty, use an API key. |

## Known gaps in 0.3.4
- **0.2.1 does not update itself.** Install 0.2.2 by hand once; from then on updates come from inside the app → [Installing](Installing#updates).
- **Mac:** quitting from the Dock's menu or logging out ends the editor **without asking** about unsaved changes. Closing the window and **Cmd+Q** do ask. From 0.3.2 the text is not lost: the next start offers it → [Files and folders](Files-and-folders#when-the-editor-or-the-computer-stops-from-032).
- **Windows** installer is not signed: SmartScreen warns once.
- **Mac:** Apple chips only (no Intel build yet).
- **Language:** some messages and the system menu are English only.
- **Moving files outside the editor** can leave the log behind → [[Files and folders|Files-and-folders]].
- **Linked files:** scanned PDFs cannot be read; only the first 24,000 characters are sent.
- Look and shortcuts are the same for all documents.
- **Saving to a network drive that hangs** can hold the window until the drive answers.
- **Outline:** a markdown heading underlined with `===` or `---` is not listed; write it with `#`.
- **LaTeX hints** do not check formulas, and read braces and environments in the open file only.
- **LaTeX:** the look for an installation and the folders it searches have been tried on a Mac only.

Found something else? → [[Troubleshooting and bug reports|Troubleshooting-and-bug-reports]]

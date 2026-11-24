# Limits and known issues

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
| **Other AI tools** | Text from ChatGPT, DeepL and the like cannot be detected. State that use yourself → [[The AI log|The-AI-log]]. |
| **Personal data** | The editor does not check your text or questions for personal data. |
| **Claude Code** | Anthropic's terms do not clearly say whether another app may start Claude Code under a Pro or Max subscription. The editor never reads or stores the sign-in, but if you want certainty, use an API key. |

## Known gaps in 0.1.0
- **No automatic updates.** Download new versions from the [Releases page](https://github.com/dozwa/cowriting-editor/releases).
- **Windows** installer is not signed: SmartScreen warns once.
- **Mac:** Apple chips only (no Intel build yet).
- **Language:** some messages and the system menu are English only.
- **Moving files outside the editor** can leave the log behind → [[Files and folders|Files-and-folders]].
- **Linked files:** scanned PDFs cannot be read; only the first 24,000 characters are sent.
- **Word export:** page layout and fonts are set in Word afterwards.
- Look and shortcuts are the same for all documents.

Found something else? → [[Troubleshooting and bug reports|Troubleshooting-and-bug-reports]]

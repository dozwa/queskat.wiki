> **TL;DR**
> - Look up your problem in the table below.
> - Still stuck? Click the red **Report a bug** button (top right).
> - The editor **sends nothing itself**: it prepares a report, you see every character and send it yourself.

## Common problems

| Problem | Try this |
|---|---|
| **"Ask" is greyed out** | Set up the AI first → [Setting up the AI](Setting-up-the-AI). Or wait: an answer is still coming. |
| **Test the connection fails** (local model) | Is Ollama or LM Studio running? Is a model downloaded? Is the address right (`http://localhost:11434/v1` for Ollama, `http://localhost:1234/v1` for LM Studio)? |
| **Test the connection fails** (API key) | Copy the key again, without spaces. Check that your account has credit. |
| **The address of the API is marked red** | It begins with `http://` and leads into the internet, or is no address. Use `https://` → [Setting up the AI](Setting-up-the-AI#which-addresses-work-from-034). |
| **The editor asks for my key again** | You changed the address, or this document has its own. Each address has its own key → [Setting up the AI](Setting-up-the-AI#your-key-belongs-to-its-address-from-034). |
| **"The AI did not answer in time"** | Nothing came for five minutes. Check the connection and ask again. With a large model on your own computer, try a smaller one. |
| **Answers are cut off** | Settings… → The AI → raise or clear **Longest answer, in tokens**. |
| **Answers are poor or ignore the rules** | Try a larger model. Small local models often struggle. |
| **"Zotero with Better BibTeX is not running"** | Start Zotero. Install the Better BibTeX add-on if you haven't. |
| **Export: "A PDF needs a program that typesets it"** | Choose **Typst** under **Typeset with**. Word export always works. |
| **"No LaTeX was found on this computer"** | Install the LaTeX the dialog names and click **Check again**. If it is installed already, click **Choose folder…** and choose its folder → [Writing LaTeX](Writing-LaTeX#is-latex-installed). |
| **LaTeX "is in … but could not be started"** | That installation is broken or was removed. Repair or reinstall it, or choose the folder of another one. |
| **Export: "pandoc was not found"** | The installation is incomplete. Reinstall the editor. |
| **Citation keys stay as `[@key]` in the PDF** | The key is not in Zotero or your bibliography file. The Sources tab lists missing keys. |
| **I can't find the `.queskat` folder** | It is hidden → [Files and folders](Files-and-folders). |
| **My document cannot be opened, and I had not saved** | If text was kept, the editor offers it: **Save it as a file…** → [Files and folders](Files-and-folders#when-the-document-cannot-be-opened-from-034). |
| **git is off for my document** | You have not yet said that you trust the repository. Click **Sync…** → [Syncing with git](Syncing-with-git#do-you-trust-this-repository-from-034). |
| **The log is gone after renaming** | Open the file again; the editor offers to continue the old log. Next time use **Move…**. |
| **Live review says "paused"** | The hourly limit is reached. It continues later, or raise it in Settings… → Live review. |

## Report a bug
1. Click **Report a bug** (top right), or Settings… → About → **Report a bug…**
2. Fill in: **What you did**, **What happened**, **What you expected instead**.
3. Optional ticks:
   - add the editor's version, system and AI model
   - add the **technical log of the last 10 minutes** (no text of yours, no file names, no keys)
4. Look at **What goes out**: that is exactly what will be sent.
5. Click **Open as mail**, **Open as GitHub issue**, or copy the report.

![The bug report form](images/bug-report.png)

> [!TIP]
> Does the bug depend on your text? Use **Save a file to attach…** and tick that your document's text may go into it. Send that file **by mail**, not as a public GitHub issue.

## Ideas and wishes
Settings… → About → **Give feedback…** works the same way: choose *Something is missing*.

## Supporting the editor
Every tenth start the editor asks, once, for a coffee, feedback or a star on GitHub. After a coffee or feedback it stays quiet for twenty starts, and after a star it never asks for one again.

**See also:** [[Limits and known issues|Limits-and-known-issues]] · [[FAQ|FAQ]]

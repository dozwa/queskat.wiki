> **TL;DR**
> - A document in a **git repository** gets **Sync…** in the top bar: commit, pull and push without leaving the editor.
> - The editor uses the **git on your computer**, with its sign-in. It keeps no passwords or tokens.
> - **Nothing is forced**, stashed or rebased. Where both sides changed the same lines, you choose.
> - You decide what happens to the editor's own files (`.queskat/`) in the repository.
> - If a repository brings **programs of its own**, the editor asks before git runs them.

New in alpha 0.2.3. It works for markdown and LaTeX, with any server (GitHub, GitLab, your own) or none.

## "Do you trust this repository?" (from 0.3.4)

A repository can name programs in its settings, or bring **hooks** (small programs git runs at a commit or a pull). That is usual where you or your group set them up. But in a folder **someone sent you**, such a program could do anything on your computer that you can.

So the editor looks first, without running anything. If it finds such programs, it lists them and asks:

| Answer | What it means |
|---|---|
| **Trust this repository** | git works here as usual. You are asked again only if the programs change |
| **Leave git off here** | The editor runs no git in this repository |
| **Not now** | The same for now; you are asked again when the document is opened |

You can write and save in any case. To answer later, or to change a no, click **Sync…**.

Not asked about: programs you set up for your whole computer, such as Git LFS. Most repositories name none, and then there is no question. Your answer is kept on your computer only.

## The first time: the editor's own files

When you open a document in a repository for the first time, the editor asks what should happen to its own files beside the document (the AI log, the chats, saved states, the plan):

| Answer | What it means |
|---|---|
| **Leave them out, on this computer only** | Nothing in the repository changes. The files stay here and reach nobody. On another computer the question is asked again |
| **Leave them out, for everyone** | Three lines go into `.gitignore`, which is then yours to commit. Co-authors get the rule, never the files |
| **Commit them along with the document** | The whole folder is offered with every commit. Everyone with access to the repository can read your questions and the answers |

**Not now** asks again when the document is opened. You can change the answer later in the Sync dialog (**Change…**).

A `.gitignore` that is not written as UTF-8 is left as it is, and the editor says so. Save it as UTF-8, or add the lines yourself.

## Commit

1. Click **Sync…**. The button shows what waits: *"2 changed · ↑1 · ↓3"*.
2. Tick the **files to commit**. The document and what it names (pictures, the bibliography) are ticked already; other files and disclosure files are not.
3. Write what you changed, and click **Commit**.

- A commit takes the ticked files and nothing else. What you staged outside the editor stays as it is.
- Files LaTeX makes while building, and the PDF built from a `.tex`, are never offered.
- If you asked the AI about the document since its last commit, the editor adds a line to the message that says so: *"AI use: 3 requests to the AI about this document since its last commit, recorded in the QuesKat log."*
- **Takes too long?** A hook or a signature can hold a commit. **Stop** ends it, as it ends a pull or a push (from 0.3.4).

## Pull and push

| Button | What it does |
|---|---|
| **Pull** | Fetches what the server has and takes it, where that only moves your branch forward. The document is loaded again |
| **Push** | Sends your commits. Never forced: if the server has commits you lack, pull first |

If the server does not accept the sign-in, run `git push` once in a terminal in that folder and sign in there. After that it works from the editor too.

## When both sides have commits

Pull says so and changes nothing. **Merge** puts the two together:

- Where you and the server changed **different lines**, the merge is done in one step.
- Where both changed the **same lines**, the merge waits. The dialog shows each such place with both versions: choose **Mine**, **Theirs** or **Both, mine first**, then **Solve this file so**.
- A file that is no text, or that one side deleted, is taken whole from one side.
- **Finish the merge** makes the commit that joins both sides. **Stop the merge** puts everything back as it was.

While a merge waits, the editor does not commit, pull or push.

## LaTeX build files

If the repository versions files that LaTeX makes while building (`.aux`, `.log`…), the dialog offers to **take them out of the versioning**. The files stay on your computer; their kinds go into `.gitignore`, as one commit of its own.

## With Overleaf

Overleaf does not take a push by itself. After you push, pull the changes from GitHub in Overleaf by hand (Menu → GitHub) before you go on writing there.

## When the file changes outside the editor

A pull in a terminal, a sync service or another program may write the file while it is open.

- With **nothing unsaved** in the window, the editor loads the file again, keeps the cursor where it was, and says so.
- With **unsaved changes**, you choose: compare the two texts, take the file's (yours is then kept as a [[saved state|Going-back-to-a-saved-state]]), or keep yours.
- A save never writes over what another program wrote without asking.

## Good to know

- The editor does nothing in a repository that is **on no branch** or in the middle of a rebase, and says why.
- A repository connected to **no server** can still be committed to; the commits stay on your computer.
- **Git must be installed** on your computer ([git-scm.com](https://git-scm.com)). The editor brings none along.

**See also:** [[Writing LaTeX|Writing-LaTeX]] · [[Files and folders|Files-and-folders]] · [[Privacy|Privacy-and-what-is-sent-where]]

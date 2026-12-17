> **TL;DR**
> - Switch it on: **Settings… → Files → Keep saved states**. It is **off** until you do.
> - **States…** (top bar) lists them. Choose one to see what would come back and what would go, then **Restore**.
> - Restoring can itself be undone: the text just before is kept as one more state.
> - **The AI log is never cut.** Restoring adds a line to it, and the disclosure says so.

## Step by step
1. **Settings… → Files**: tick **Keep saved states** and set how many (10 unless you say otherwise, 50 at most).
2. Write and save as usual. The editor keeps the text as you saved it, at most one state every five minutes; beyond the number you set the oldest go.
3. Click **States…** in the top bar. Each state shows date, time and words.
4. Choose one: you see, paragraph by paragraph, what would come back and what would go.
5. Click **Restore**.

## What happens to the record of AI use
The log is only ever added to; your disclosure rests on that. Restoring adds one line that says when the document was set back and to which state. From then on the Log tab, the answers to classify, the counts and the disclosure leave out what was asked between that state and the restoring: it belongs to a text you gave up. It stays in the file, and going back to the state kept just before the restoring brings it back.

So that this is no way around the record:
- Text from an answer that was set aside is still found as the AI's when it comes into the document. → [[AI text in your document|AI-text-in-your-document]]
- The disclosure lists every restoring with its two moments.

## If the file was changed outside the editor
When a sync, a pull or another program changed the file while it was open, **Restore** is refused (from 0.3.4), so that nothing is written over unseen. Close the dialog, choose in the red band which text stays, and restore then.

## What does not go back
The AI's notes, the plan, the hints ticked off, the last reference check and pictures.

## Good to know
- States are whole copies in the document's `.queskat` folder, under `states/`.
- A folder under version control or in a cloud service has its own history as well.
- In a [[project of several files|Projects-of-several-files]] each file has its own states.
- The CoWriting plugin and older versions of the editor do not know the restoring line; they count every entry, so they disclose more, never less.

**See also:** [[Files and folders|Files-and-folders]] · [[The AI log|The-AI-log]]

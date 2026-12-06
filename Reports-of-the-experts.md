> **On `dev`, in no release yet.** In Alpha 0.2.2 an expert answers with free text that you classify as a whole. This page describes what the branch `dev` holds and what comes with the next alpha; until then you have it only if you build the editor yourself.

> **TL;DR**
> - An expert answers with a **report**: one sentence on the whole, then **single points** as cards.
> - A point is a **problem** (major, medium, minor) or an **observation**.
> - Say at each problem **what became of it**. The answer as a whole needs no choice any more.
> - Experts **ask you no questions**. Questions are yours.
> - You set **how many points**, **from which weight on**, and **how much each says**.
> - A review can cover **a part** of the document: what is selected, or sections.

## What a report looks like

1. **The verdict:** one sober sentence on the text as a whole, from the expert's point of view.
2. **The points**, problems first, the weightiest first.

| Part of a point | What it says |
|---|---|
| **Problem** / **Observation** | A problem should be changed. An observation is worth knowing and needs no change |
| **major** / **medium** / **minor** | A problem's weight: the argument does not hold without a change / a reader stumbles / a small thing |
| **line 42** | Where it is. Click it to go there. Where no line fits, a few quoted words stand instead |
| The finding | What the expert noticed |
| **Why** | Why it matters for the reader or the argument |
| **Hint** | Where you can start, or which principle applies. Never a sentence for your text |

The same form holds for **Feedback** and **Consistency** in the Ask tab. **Structure**, **Language**, **Socratic** and **Explain** answer in text as before, and so does every reply in a conversation.

## Saying what became of a point

Under each point:

| Button | Means |
|---|---|
| **✓ taken up** | You changed the text as the point says |
| **✎ solved another way** | You changed it in your own way |
| **✗ not taken up** | You decided against it |

- Add a **comment** if you like, before you click.
- **Change** next to your choice lets you choose again, or set the point to **open again**.
- **All open problems: not taken up** settles the rest in one click.

## What happens to the answer as a whole

You no longer classify a report as a whole. It follows from its points:

| The points | The answer counts as |
|---|---|
| A problem is still open | to classify (the Log tab says *"2 problems open"*) |
| All taken up | ✓ used |
| All not taken up | ✗ not used |
| Anything else | ✎ changed |
| No problems, nothing said of the observations | ℹ info |

**Observations may stay open.** Only problems wait for your word.

## Setting the form

| Setting | Choices | Standard |
|---|---|---|
| **How many points** | the 3 that matter most · up to 7 · all that is noticed | up to 7 |
| **From which weight on** | major problems only · major and medium problems · minor problems and observations too | everything |
| **How much a point says** | the finding · the finding and why it matters · the finding, why it matters, and a hint | all three |

You can set it in three places. The narrower one wins:

1. **For one question:** *Form of the report* under the question field in the Ask tab. It holds for the questions you ask there.
2. **For one document:** Settings → **Reports** → tick *Only for …*.
3. **For every document:** Settings → **Reports**.

## Reviewing a part of the document

You do not have to ask for a review of everything. Open **What is reviewed** under the question field in the Ask tab:

| Choice | What is reviewed |
|---|---|
| **the whole document** | Everything. This is the standard |
| **what is selected** | The lines you selected in the text. Select first, then ask |
| **sections** | The sections you tick in the list of headings. A section holds its subsections |

- It holds for an **expert** you choose under *Who to ask* and for the **ready-made requests** (Feedback, Structure, Language…). A question you type to the assistant is about what it says.
- In the **Experts** tab, *Review a part…* at an expert opens the Ask tab with that expert chosen and the choice open. *Ask for a review* there reviews the whole document.
- Places keep the **line numbers of the whole document**, so a click still goes to the right line.
- Sections are read anew when you send, so the lines fit the text as it is then.
- It works the same in a `.tex` file, by `\section` and its kin.
- A **reply** stays with the part the conversation began with.

**What the AI is given**

| *Send this part alone* | The AI gets |
|---|---|
| not ticked (standard) | The whole document to read, so that it knows what the part belongs to. It comments on the part only |
| ticked | The marked lines and the document's headings, nothing else of the document. Less is sent, but the AI cannot see what stands elsewhere |

The answer starts with *"Covers only lines 40–88 (Discussion)"*. The Log tab, the AI log and the prompts appendix name the part too, so a review of a part is never taken for one of the whole document.

## Replying

You can reply to a report as before, with the field under it. The expert answers in text, as a colleague would, and that reply is classified in the usual way → [[Classifying answers|Classifying-answers]]. To argue about one point, name it in your reply.

## In the log and the disclosure

- The **log** keeps the answer as the AI wrote it, the points read from it, and every word you said on a point, with its time.
- The **disclosure** counts the points: *"Reports of single points: 4 (problems: 9, observations: 3; taken up: 5, solved another way: 2, not taken up: 3, open: 2)"*.
- The **prompts appendix** lists every point with what became of it and your comment.

## Good to know

- **Answers from before** stay as they were: text with tick boxes, classified as a whole.
- If a model **does not keep to the form**, its answer is shown as the text it is, and you classify it as a whole.
- Hints of [[Live review|Live-review]] are not reports. They work as before.

**See also:** [[Experts|Experts]] · [[Classifying answers|Classifying-answers]] · [[Disclosure|Disclosure]] · [[Settings|Settings]]

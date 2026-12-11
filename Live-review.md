> **TL;DR**
> - Experts **read along while you write** and leave short hints.
> - Open the **Live review** tab (Cmd/Ctrl+3) and tick **Live review** to turn it on. It is **off** until you do.
> - No **Live review** tab? It is added under **Settings… → Text and look → Tabs of the side panel**; Cmd/Ctrl+3 opens it anyway.
> - Under **Who watches** tick the experts you want.
> - Hints arrive when you pause typing (20 seconds by default), at most once a minute.

![Live review with a hint from The Architect](images/live.png)

## Step by step
1. Open the **Live review** tab.
2. Tick **Live review** at the top.
3. Under **Who watches**, tick two or three experts. Fewer is calmer.
4. Write. When you pause, the paragraphs you changed are sent.
5. Hints appear under **Hints**, with a line number. Click **line …** to jump there.
6. Click **Classify or reply** if you want to answer a hint.

## Make it yours
In **Settings… → Live review** you set the pace:

| Setting | Standard | Range |
|---|---|---|
| **Pause before a review** | 20 seconds | 5 – 600 seconds |
| **Time between two reviews** | 60 seconds | 15 – 3600 seconds |
| **Reviews in an hour** | 20 | 1 – 120 |
| **Hints from one review** | 3 | 1 – 10 |

**Hints from one review** is a ceiling the AI is told, together with the request to choose the hints that matter most. If it sends more all the same, you see them all.

Tick **Only for *your-file*.md** to use a different pace for one document.

![Live review settings](images/settings-live.png)

## Good to know
- Only paragraphs you **changed** are sent, not the whole document. What was there before you turned it on is not sent.
- Every review is one request to your AI provider and one entry in the log. With a paid API, more reviews cost more.
- The status line tells you what is going on: *reviewing…*, *waiting*, *paused* (hourly limit reached) or *failed* (it tries again after your next change).

**See also:** [[Experts|Experts]] · [[Settings|Settings]]

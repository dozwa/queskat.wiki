> **TL;DR**
> - At the first start the editor asks **"Set up the AI"**. You can also do it later in **Settings… → The AI**.
> - Choose one of four kinds. The simplest: **Claude, with an Anthropic API key**.
> - Want nothing to leave your computer? Choose **A model on this computer (Ollama, LM Studio)**.
> - Click **Test the connection**, pick a **Model**, click **Save**.
> - You can write without any AI at all.

![The "Set up the AI" window](images/setup-ai.png)

## The four kinds of AI

| Choice in the app | What you need | Where your text goes |
|---|---|---|
| **Claude, with an Anthropic API key** | An API key from [console.anthropic.com](https://console.anthropic.com) | To Anthropic, when you ask |
| **A model on this computer (Ollama, LM Studio)** | [Ollama](https://ollama.com) or [LM Studio](https://lmstudio.ai) installed, with a model downloaded | **Nowhere.** It stays on your computer |
| **Claude Code on this computer, with its own sign-in** | Claude Code installed and signed in | To Anthropic, through Claude Code |
| **Another provider (OpenAI-compatible API)** | The provider's address and a key | To that provider, when you ask |

> **What is a "model"?** The AI program that writes the answers. Providers offer several, from small and fast to large and thorough. Larger models usually give better feedback.

## Step by step
1. Open **Settings…** (top right) → **The AI**.
2. Click the kind you want.
3. Fill in what it asks for:
   - **API key**: paste your key. It is kept in your computer's key store, never in a file.
   - For a model on your computer the **Address of the API** is filled in for you.
4. Click **Test the connection**. You see *"Connected: … models"*.
5. Choose a **Model** from the list.
6. Click **Save**.

![The AI settings with an Anthropic key](images/settings-ai-anthropic.png)

With a model on your computer, the address is filled in and you only choose the model:

![The AI settings with a local model](images/settings-ai-local.png)

## Your key belongs to its address (from 0.3.4)
The editor keeps an API key **for the address it was given for** and sends it nowhere else. If you change the **Address of the API**, the key field is empty again: enter the key that belongs to the new address. Change the address back, and the first key is there again.

**Coming from an earlier version?** The key you had stored is kept for the address set in your settings. You enter a key again only

- for a document that uses **an AI address of its own**, and
- for the **other kind of provider**, if you had stored a key for that one too.

## Which addresses work (from 0.3.4)

| Address | Works? |
|---|---|
| `https://…` | Yes, always |
| `http://` to **this computer** (`http://localhost:11434/v1`) | Yes. Nothing leaves it |
| `http://` to a server in **your own network** | Yes, with a note: your key and your text travel unencrypted. Use it only in a network you trust |
| `http://` to **anything else** | No. Your key and your text would go unencrypted through the internet |

Your own network means a number such as `192.168.1.20`, a name without a dot (`modelserver`), or a name ending in `.local`, `.lan`, `.internal` or `.home.arpa`. Does your office server have a name like `gpu.institute.edu`? Use `https://`, or its number in the network.

## Make it yours
- **A different AI for one document:** tick **Only for *your-file*.md** at the top of the page. That document then uses its own provider and model.
- **Shorter answers:** set **Longest answer, in tokens**. 1,000 tokens ≈ 750 English words. Empty means no limit.

## Good to know
- **"untested model"**, shown in yellow at the bottom left: the editor has not yet checked whether this model keeps to the rules (no ghostwriting, no made-up references). Right now *every* model shows this. It still **cannot change your text**, and everything is still logged.
- Some small models **cannot use tools**. They get your whole document with each question and cannot write notes. The editor tells you.
- **Claude Code:** Anthropic's terms do not clearly say whether another app may start Claude Code under a Pro or Max subscription. If you want to be sure, use an API key. Details: [[Limits and known issues|Limits-and-known-issues]].
- **What Claude Code may do here:** for each question the editor starts your own `claude` program with every tool of its own switched off (files, shell, web); it gets only the editor's tools, which cannot write your document, and a call that reports any other tool is stopped. Your Claude Code settings, memory, plugins, skills and MCP servers are not loaded, the conversation is not kept, and the editor never reads or stores the sign-in.
- What exactly is sent where: [[Privacy|Privacy-and-what-is-sent-where]].
- **For the technically curious:** a key in the environment variable `ANTHROPIC_API_KEY` is used where none is stored, and from 0.3.4 only for Anthropic's own address.

**See also:** [[First steps|First-steps]] · [[Settings|Settings]]

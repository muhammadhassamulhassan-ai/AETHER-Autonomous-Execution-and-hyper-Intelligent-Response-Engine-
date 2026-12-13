# AETHER — Autonomous Execution & Hyper-Intelligent Response Engine

**Version 2.1.0 · Python 3.10+ · AI-first assistant (DeepSeek / Claude / GPT) with voice and a desktop GUI**

AETHER is an **AI agent**: an LLM is its brain. It understands English, Urdu and Roman-Urdu, chats,
remembers facts about you, and **controls your PC through tools** that the AI chooses and calls itself.

## How the AI is used

```
you (voice / typed / GUI)
        │
        ▼
   brain.process()
        │  0. waiting for a yes/no?  (delete · shutdown · restart always ask first)
        │
        │  1. AI BRAIN  ──►  LLM reads: your message + chat history + what it knows about you
        │        │            ├─ plain answer ............................. → reply
        │        │            └─ tool call  {"tool": "open_app", ...} ..... → ActionEngine runs it
        │        │                    │  information tools (find_file, list_directory, web_search,
        │        │                    │  list_processes) and ERRORS go back to the AI, which
        │        │                    ▼  summarises, retries differently, or calls another tool
        │        │               up to 4 think → act → observe steps
        │
        │  2. RULE ENGINE  ◄── only when the AI is switched off or unreachable (offline backup)
        ▼
     reply  →  console · GUI · spoken (TTS)
```

* **Providers** are tried in order: the one named by `AETHER_PRIMARY_MODEL`, then `AETHER_FALLBACK_MODEL`,
  then any other provider that has a key (DeepSeek, OpenAI, Anthropic).
* At start-up AETHER **tests the AI connection** and tells you (console + GUI chip) which provider/model is live,
  or exactly why it failed (wrong key, wrong model name, …).
* Memory: facts (`remember that my birthday is July 15`) and tasks are stored in SQLite and given to the AI every turn.

## Setup

```bash
pip install -r requirements.txt
copy .env.example .env      # then put your key(s) in .env
python main.py --text --gui # GUI, typed commands (no microphone needed)
python main.py              # voice + GUI
```

`.env` example (DeepSeek as the primary brain):

```
DEEPSEEK_API_KEY=your-key
AETHER_PRIMARY_MODEL=deepseek
AETHER_DEEPSEEK_MODEL=deepseek-v4-flash
```

## Run modes

| Command | What you get |
|---|---|
| `python main.py` | voice + GUI window |
| `python main.py --text --gui` | GUI window, typed input (no mic) |
| `python main.py --text` | text console |
| `python main.py --no-gui` | voice only |
| `python main.py --wake-word` | spoken commands need "Hey AETHER" |
| `python main.py --no-ai` | offline rule engine only |

## The GUI (`interface.py`)

Chat window · animated status orb (idle / listening / thinking / speaking) · **AI chip** showing the live
provider/model · quick-action buttons · switches for **Microphone**, **Voice replies** and **AI brain** ·
pending tasks · settings dialog (name, speech language, personality).

## Things you can say / type

`open chrome` · `open downloads folder` · `find file notes.txt` · `volume up` / `set volume to 40` / `mute` ·
`search google for latest AI news` · `play kesariya` · `list processes` · `close notepad` ·
`add a task to buy milk` · `show my tasks` · `remember that my sister's name is Ayesha` ·
`what is my birthday?` · or just talk: *"explain quantum computing simply"*.
Urdu / Roman-Urdu works too: `chrome kholo`, `meri file notes.txt dhundo`.

## Safety

* Deleting a file moves it to the **Recycle Bin** (needs `send2trash`) and always asks **yes / no** first.
* Shutdown / restart ask for confirmation too, and Windows gives a 30-second cancel window (`shutdown /a`).
* System processes (svchost, lsass, …) are protected from `kill`.

## Files

| File | Role |
|---|---|
| `main.py` | entry point, GUI/voice/text loops, start-up, shutdown |
| `brain.py` | AI agent loop, providers, rule-engine backup, memory handlers |
| `actions.py` | the tools: files, apps, volume, processes, web |
| `interface.py` | CustomTkinter GUI |
| `voice.py` | speech-to-text and text-to-speech |
| `core.py` | kernel, config, memory (SQLite), event bus |
| `env_loader.py` | loads `.env` and applies it to the config |

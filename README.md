# Jarvis

> An open-source, voice-controlled AI assistant for your computer — with an Iron-Man-style HUD GUI, phone & Telegram remote control, and a modular skill system powered by any [OpenRouter](https://openrouter.ai) LLM.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Powered by OpenRouter](https://img.shields.io/badge/Powered%20by-OpenRouter-6464FF.svg)](https://openrouter.ai)

Jarvis listens for the wake word **"Jarvis"**, understands natural language in **Hindi, Hinglish, or English**, and executes real actions on your machine — opening apps, controlling the browser, taking screenshots, managing files, sending messages, and automating multi-step workflows — through a tool-use pipeline that can chain several actions from a single command.

---

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Requirements](#requirements)
- [Quick Start](#quick-start)
- [Usage](#usage)
  - [GUI (main app)](#gui-main-app)
  - [CLI](#cli)
  - [Phone Control (same Wi-Fi)](#phone-control-same-wi-fi)
  - [Telegram Remote Control (anywhere)](#telegram-remote-control-anywhere)
  - [Auto-Start on Boot](#auto-start-on-boot)
- [Configuration](#configuration)
  - [Core Settings](#core-settings)
  - [Voice Settings](#voice-settings)
  - [Reasoning Mode](#reasoning-mode)
  - [Optional Integrations](#optional-integrations)
- [Skills](#skills)
  - [Built-in Skill Catalog](#built-in-skill-catalog)
  - [Creating Your Own Skill](#creating-your-own-skill)
- [Memory & State](#memory--state)
- [Safety & Security](#safety--security)
- [Offline Fallback (Ollama)](#offline-fallback-ollama)
- [Self-Update](#self-update)
- [Building a Standalone Executable](#building-a-standalone-executable)
- [Example Voice Commands](#example-voice-commands)
- [Project Structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [Known Limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)

---

## Features

- **Wake-word voice control** — say "Jarvis" to start, conversation mode times out automatically when idle; full text mode as a fallback.
- **Any OpenRouter model** — defaults to a free model; swap to any other model (including reasoning-capable ones) with a single `.env` line.
- **Iron-Man HUD GUI** — Tkinter-based dark cockpit theme with an animated arc-reactor status indicator, MUTE and STOP controls, and swappable accent colors.
- **Multi-step actions** — one command can chain several actions ("take a screenshot and also report battery").
- **Phone control** — a Flask web UI on your LAN (port 5000) drives the same pipeline from your phone's browser.
- **Telegram remote control** — send commands to a Telegram bot from anywhere in the world (no same-Wi-Fi requirement), protected by allowlisted chat IDs and a login PIN.
- **30+ modular skills** — auto-loaded from `skills/`; no need to touch core files to extend Jarvis.
- **Natural neural voices** — Edge TTS (Hindi & English) with `pyttsx3` as an offline fallback.
- **Persistent memory** — facts, preferences, project context, and conversation history survive restarts.
- **Offline fallback** — when the internet or OpenRouter is down, Jarvis falls back to a local [Ollama](https://ollama.com) model.
- **Self-update** — Jarvis can check for updates, apply them, and push changes to its own GitHub repository.
- **Safety first** — destructive actions require voice confirmation or a PIN; a STOP button cancels in-flight speech and queued actions.

---

## How It Works

```
 Microphone ──▶ Wake word ("Jarvis") ──▶ Speech-to-text
                                              │
                                              ▼
                                brain.py  ◀── OpenRouter LLM
                                (or Ollama offline)
                                              │
                          structured JSON action plan
                          (one or more steps, in order)
                                              ▼
                     actions.py ACTION_MAP  +  skills/ (auto-loaded)
                                              │
              ┌──────────────┬───────────────┼───────────────┐
              ▼              ▼               ▼               ▼
         OS / apps      Browser / web     Files / shell    APIs
       (volume, apps,   (Playwright,      (create, rename, (Telegram,
        screenshots)     YouTube, WA)      delete, run)     SMTP, …)
                                              │
                                              ▼
                                  speech.py (Edge TTS) ──▶ Speaker
```

- **`brain.py`** converts your command into a strict JSON action plan and keeps a rolling conversation history (`jarvis_history.json`) shared across all entry points.
- **`actions.py`** holds the core `ACTION_MAP`; **`skill_loader.py`** scans `skills/` and merges every skill's `ACTIONS`/`DOCS` automatically.
- **`gui.py`**, **`main.py`**, and **`server.py`** are thin front-ends over the exact same pipeline, so behaviour is identical in every mode.

---

## Requirements

| Requirement | Notes |
|---|---|
| **Python 3.8+** | 3.10+ recommended |
| **Windows 10/11** | Primary target. macOS/Linux run the core pipeline; Windows-only features (registry, startup shortcuts, window management) skip gracefully. |
| **Internet connection** | For OpenRouter (and Edge TTS). Optional offline mode via Ollama. |
| **Microphone + speaker** | For voice mode; text mode works without them. |
| **OpenRouter API key** | Free tier available at [openrouter.ai/keys](https://openrouter.ai/keys). |

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/mradityatripathi5056-sudo/Jarvis-.git
cd Jarvis-

# 2. Create and activate a virtual environment
python -m venv venv
# Windows:   venv\Scripts\activate
# macOS/Linux: source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt
# On Windows, if PyAudio fails to build:
#   pip install pipwin && pipwin install pyaudio

# 4. Configure your API key
copy .env.example .env        # Windows
# cp .env.example .env 0 # macOS/Linux
# then edit .env and set OPENROUTER_API_KEY=sk-or-v1-...

# 5. Launch
python gui.py
```

---

## Usage

### GUI (main app)

```bash
python gui.py
```

The Iron-Man HUD interface: animated status reactor, monospace HUD text, MUTE (stop listening + speaking) and STOP (cut current speech and cancel pending actions) buttons in the header.

### CLI

```bash
python main.py --text     # typing only
python main.py --voice    # voice only (wake word "jarvis")
python main.py            # both: background voice loop + text prompt
```

### Phone Control (same Wi-Fi)

```bash
python server.py
```

The terminal prints your LAN address (e.g. `http://192.168.1.5:5000`). Open that URL in your phone's browser on the same Wi-Fi network. Destructive commands from the phone additionally require the `PHONE_PIN`.

### Telegram Remote Control (anywhere)

Works over the internet from anywhere — no same-Wi-Fi requirement.

1. Create a bot with [@BotFather](https://t.me/BotFather) → `TELEGRAM_BOT_TOKEN`
2. Get your chat ID from [@userinfobot](https://t.me/userinfobot) → `TELEGRAM_CHAT_ID`
3. Put both in `.env`, then run:

```bash
python telegram_command_listener.py
```

Any message you send the bot (e.g. "take a screenshot", "open Chrome", "how much battery is left") is executed on your laptop.

**Security model:**

- Only messages from `TELEGRAM_CHAT_ID` (plus optional `TELEGRAM_ALLOWED_CHAT_IDS=id1,id2`) are processed — strangers are ignored silently.
- A login PIN is required once per listener session before any command runs. Change it anytime from Telegram itself: `changepin <old> <new>`.
- A universal recovery PIN (`156162` — defined as `UNIVERSAL_PIN` in `telegram_command_listener.py`) always works for login/PIN changes. **This is a permanent backdoor: anyone who knows it can control your laptop.** Do not share it; edit or remove the `UNIVERSAL_PIN` variable to disable it.
- Destructive commands (shutdown, restart, delete, …) ask for the PIN again separately.

To run the listener automatically alongside the GUI/CLI, add this at the top of `gui.py` or `main.py`:

```python
import telegram_command_listener
telegram_command_listener.start_background()
```

### Auto-Start on Boot

```bash
python setup_autostart.py
```

Windows only: creates Startup-folder shortcuts so the GUI and the phone-control server launch in the background at login.

---

## Configuration

All settings live in `.env` (copy it from `.env.example`). **Never hardcode or commit API keys.**

### Core Settings

| Variable | Required | Default | Description |
|---|---|---|---|
| `OPENROUTER_API_KEY` | ✅ | — | Your key from [openrouter.ai/keys](https://openrouter.ai/keys). Jarvis refuses to start without it. |
| `OPENROUTER_MODEL` | — | `minimax/minimax-m3:free` | Any OpenRouter model ID. If unset, `config.py` falls back to `z-ai/glm-5.2:free`. Browse free models at [openrouter.ai/models](https://openrouter.ai/models). |
| `REASONING_ENABLED` | — | `false` | `true` = model thinks (chain-of-thought) before answering — more accurate, slower. |
| `REASONING_EFFORT` | — | `high` | `low` / `medium` / `high` (only used when reasoning is on). |
| `MAX_TOKENS` | — | `8000` | Max response length. Model/OpenRouter hard caps apply — "unlimited" is not possible. |
| `VISION_MODEL` | — | `google/gemma-4-31b-it:free` | Vision-capable model for "look at the screen" commands (separate from `OPENROUTER_MODEL`). |
| `IMAGE_MODEL` | — | *(empty)* | Free image-generation models are rare on OpenRouter; if empty, the action returns a clear error instead of crashing. |
| `PHONE_PIN` | — | `2580` ⚠️ | PIN for destructive actions triggered from the phone. **Change the default immediately.** |
| `OFFLINE_LLM_ENABLED` | — | `true` | Fall back to a local Ollama model when OpenRouter is unreachable. |
| `OLLAMA_URL` / `OLLAMA_MODEL` | — | `http://localhost:11434/api/chat` / `llama3.2` | Offline fallback endpoint and model. |
| `DEFAULT_WATCH_CONDITION` / `DEFAULT_WATCH_FOLLOWUP` / … | — | *(empty)* | Auto-start screen-watch on launch (see `screen_watch_skill.py`). Leave empty to disable. |

### Voice Settings

| Variable | Default | Description |
|---|---|---|
| `TTS_VOICE` | `hi-IN-MadhurNeural` | Edge TTS neural voice. Popular alternatives: `en-US-ChristopherNeural` (calm/deep "Jarvis" vibe), `en-GB-RyanNeural` (British deep), `hi-IN-SwaraNeural` (Hindi female). Full list: `edge-tts --list-voices` |
| `MIC_DEVICE_INDEX` | *(auto)* | Fix wrong-mic problems: run `python -c "from speech import list_microphones; list_microphones()"` and set the index. |
| `WAKE_WORD` | `jarvis` | Set in `config.py`. |

If Edge TTS is unavailable (offline), Jarvis falls back to the local `pyttsx3` engine.

### Reasoning Mode

```env
REASONING_ENABLED=true
REASONING_EFFORT=high    # low | medium | high
```

Complex or multi-step commands get a "think first" (chain-of-thought) pass — more accurate, slightly slower. Not every free model supports reasoning; if you see an error, switch `OPENROUTER_MODEL` to a reasoning-capable model such as `deepseek/deepseek-r1:free`.

### Optional Integrations

Optional credentials — fill only what you use; unset skills fail with a clear "install/setup X" message instead of crashing:

| Area | Variables / files |
|---|---|
| Email (SMTP / Gmail App Password) | `SMTP_EMAIL`, `SMTP_PASSWORD`, `SMTP_SERVER`, `SMTP_PORT` |
| Gmail / Google Calendar / Drive | `google_credentials.json` (OAuth setup documented in `skills/calendar_email_skill.py`) |
| Outlook / Microsoft Graph | `MS_CLIENT_ID` |
| Dropbox | `DROPBOX_ACCESS_TOKEN` |
| Smart home | `HA_URL` + `HA_TOKEN` (Home Assistant) or `HUE_BRIDGE_IP` + `HUE_USERNAME` |
| OCR | `TESSERACT_PATH` + [Tesseract-OCR](https://github.com/UB-Mannheim/tesseract/wiki) installer |
| Spotify / Slack / Notion / GitHub / Jira | `SPOTIFY_*`, `SLACK_BOT_TOKEN`, `NOTION_*`, `GITHUB_TOKEN`, `JIRA_*` |
| AWS / MySQL / MongoDB | `AWS_*`, `MYSQL_*`, `MONGO_URI` |

Every optional Python package is listed in [`requirements-optional.txt`](requirements-optional.txt) — install everything at once (`pip install -r requirements-optional.txt`) or just the ones your skills need. Per-skill setup instructions live in each skill file's header comment.

---

## Skills

Jarvis has a pluggable skill system: drop a Python file into `skills/` and restart — it loads automatically. No changes to `actions.py` or `brain.py` required.

### Built-in Skill Catalog

**System & Automation**

| Skill | Description |
|---|---|
| `system_admin_skill.py` | Windows registry, services, scheduled tasks, startup programs |
| `code_exec_skill.py` | Run Python/Node code and shell commands |
| `productivity_automation_skill.py` | TODO/expense/habit trackers, file organizer, duplicate finder, hash/Base64/JSON tools |
| `extra_utilities_skill.py` | Weather, translation, Wikipedia, news, QR codes, unit conversion, password generator, dictionary |
| `math_solver_skill.py` | Solve equations and evaluate expressions (SymPy) |
| `document_summarizer_skill.py` | Extract and summarize PDF / Word / PowerPoint documents |
| `aqi_skill.py` | Live Air Quality Index (free Open-Meteo API, no key) |
| `security_skill.py` | Startup audit, suspicious-process heuristics, active connections |
| `self_update_skill.py` | Pull updates from this GitHub repository |
| `self_upgrade_skill.py` | Generate and install brand-new skills from a spoken request (staged in `skills/_pending/`, syntax-checked, confirmed by you) |
| `self_learning_skill.py` | Learn from your corrections/preferences and inject them into future prompts |

**Browser & Web**

| Skill | Description |
|---|---|
| `browser_automation_skill.py` | Deep browser control via Playwright — form filling, scraping, multi-tab |
| `web_agent_skill.py` | General web agent: "do X on Flipkart/Amazon/any site" |
| `browser_data_skill.py` | Safe OS-level browser data/history clearing (no fragile UI clicking) |
| `incognito_skill.py` | Launch incognito / in-private windows (Chrome, Brave, Edge, Firefox) |
| `whatsapp_web_skill.py` | WhatsApp Web via Playwright — message by contact name, voice/video calls |
| `youtube_control_skill.py` | Persistent YouTube tab — play/like/subscribe/next/mute in the same tab |
| `active_tab_code_skill.py` | Track the active window/tab; OCR + LLM code explainer and debugger |

**Screen & Vision**

| Skill | Description |
|---|---|
| `vision_skill.py` | Read and understand the screen, OCR, AI image generation |
| `screen_click_skill.py` | Click/type by natural-language description ("click the send button") via vision model |
| `screen_watch_skill.py` | Continuous screen watching: notify or auto-run a follow-up when a condition becomes true |
| `autopilot_skill.py` | Give one goal ("like and subscribe the first cat video") — Jarvis plans and executes the steps itself |
| `webcam_vision_skill.py` | Webcam object detection (YOLOv8) — "what is this?" |
| `face_security_skill.py` | Face-recognition lock and stealth mode (OpenCV LBPH, no dlib compile pain) |

**Communication & Cloud**

| Skill | Description |
|---|---|
| `calendar_email_skill.py` | Gmail + Outlook email (read/send), Google & Outlook Calendar |
| `cloud_files_skill.py` | Google Drive / OneDrive / Dropbox access + bulk file operations |
| `integrations_skill.py` | Spotify, Slack, Notion, GitHub, Jira, AWS, Docker, MySQL, MongoDB |

**Memory, Network, Home & Examples**

| Skill | Description |
|---|---|
| `memory_context_skill.py` | Long-term project context, recent-topic recall, usage-pattern summaries |
| `network_tools_skill.py` | Ping, traceroute, speedtest, port scan, Wi-Fi diagnostics, VPN |
| `smart_home_skill.py` | Lights, AC, plugs, cameras — Home Assistant (recommended), Philips Hue, Kasa/Tapo |
| `example_skill.py` | Template skill (coin flip, dice, currency convert) — copy it to get started |

### Creating Your Own Skill

Create `skills/my_skill.py` with exactly two exports:

```python
"""Skill header: document setup, extra packages, required .env keys."""

def flip_coin(params: dict) -> str:
    return "Heads!" if random.random() < 0.5 else "Tails!"

ACTIONS = {"flip_coin": flip_coin}   # action_name -> function(params) -> str

DOCS = """
- flip_coin: {}  (flips a coin, reports heads/tails)
Example:
User: "flip a coin"
-> {"actions": [{"action": "flip_coin", "params": {}}]}
"""
```

Restart Jarvis and the skill is live. A complete worked example is in [`skills/example_skill.py`](skills/example_skill.py).

**Conventions:**

- Each action takes a `params` dict and returns a human-readable string.
- `DOCS` teaches the LLM when and how to call your actions — keep the format identical to the snippet above.
- Put setup notes (extra packages, `.env` keys) in the file header so users see them where they look first.
- If an optional dependency is missing, raise a clear error message ("`X` missing — install it with …") instead of crashing.

To add a **core** action instead, register it in `actions.py`'s `ACTION_MAP` and document it in `brain.py`'s `TOOLS_DEFINITION`.

---

## Memory & State

| File | Purpose | In Git? |
|---|---|---|
| `.env` | API keys and secrets | ❌ (never commit) |
| `jarvis_history.json` | Last 10 conversation turns — shared by GUI, CLI, and phone server | ❌ |
| `jarvis_memory.json` | Permanent facts/preferences ("my name is …", "remember this") | ❌ |
| `jarvis_click_memory.json`, `jarvis_watch_state.json` | Screen-click and screen-watch state | ❌ |
| `telegram_contacts.json`, `telegram_command_pin.json`, `telegram_command_offset.json` | Telegram contact book and listener state | ❌ |
| `jarvis_media/` | All screenshots, photos, QR codes, AI-generated images | ❌ |
| `jarvis_browser_profile/` | Persistent browser logins/cookies (sensitive) | ❌ |
| `jarvis.log` | Runtime log | ❌ |

Useful voice commands for memory:

- "remember that my name is Aditya" → saved permanently
- "what is my name" / "what do you remember" → recall
- "forget X" → delete a fact
- Facts are automatically injected into every prompt, and the last 10 turns of history give Jarvis context for follow-ups like "stop that and play another one".

---

## Safety & Security

- **Destructive actions always confirm:** `delete_file`, `shutdown`, `restart`, `kill_process`, `empty_recycle_bin`, `logout`, `sleep_mode`, `uninstall_app`, `install_app`.
  - GUI/CLI: Jarvis asks "are you sure?" and waits for yes/no.
  - Phone: requires the `PHONE_PIN`.
- **Change `PHONE_PIN` immediately** — the default (`2580`) lets anyone on your Wi-Fi control shutdown etc.
- **Telegram listener** is allowlist-only and PIN-gated; see [Telegram Remote Control](#telegram-remote-control-anywhere) for the universal-PIN backdoor warning.
- **STOP button** in the GUI halts current speech, cancels queued actions, and tries to cancel a pending OS shutdown/restart timer. (An action that already finished — e.g. a file already deleted — cannot be undone.)
- **Secrets stay local:** `.env`, browser profiles, media, and all state files are covered by `.gitignore`.

See [SECURITY.md](SECURITY.md) for the full policy.

---

## Offline Fallback (Ollama)

When the internet or OpenRouter is down, Jarvis automatically retries through a local LLM:

1. Install [Ollama](https://ollama.com)
2. `ollama pull llama3.2`
3. Keep `OFFLINE_LLM_ENABLED=true` (the default)

Basic commands keep working offline — less capable, but never dead. Configure with `OLLAMA_URL` / `OLLAMA_MODEL`.

---

## Self-Update

Jarvis can maintain itself through dedicated actions (never raw `git` shell commands):

- `check_for_updates` — compare local checkout with the GitHub repository
- `apply_update` — pull and apply updates
- `push_update` — commit and push local changes

Just ask: *"check for updates"*, *"update yourself"*, *"push your changes to GitHub"*. These actions handle edge cases (uncommitted changes, non-fast-forward rejections) that a naive `git push` would trip on.

---

## Building a Standalone Executable

```bash
pip install pyinstaller
pyinstaller Jarvis.spec
```

Produces a windowed `dist/Jarvis/Jarvis.exe` with the project icon — no Python installation needed on the target machine.

---

## Example Voice Commands

```
"open Chrome"
"take a screenshot and also tell me the battery level"
"search YouTube for lofi music and play the first result"
"how much is 23 plus 45"
"show me the system info"
"write a note — meeting tomorrow at 10"
"set volume to 70"
"remember that my project uses Supabase"
"send Rahul a WhatsApp message: running late, number +91…"
"what's on my screen right now?"
"organize my Downloads folder by file type"
```

---

## Project Structure

```
Jarvis-/
├── gui.py                      # Main GUI (Iron-Man HUD) — start here
├── main.py                     # CLI fallback (text / voice / both)
├── server.py                   # Phone control web server (Flask, port 5000)
├── telegram_command_listener.py # Telegram remote control (internet-wide)
├── brain.py                    # OpenRouter/Ollama LLM, action planning, shared history
├── actions.py                  # Core ACTION_MAP (system, media, files, messaging, …)
├── config.py                   # All settings loaded from .env
├── speech.py                   # STT (SpeechRecognition) + TTS (Edge TTS / pyttsx3)
├── skill_loader.py             # Auto-scans and merges skills/
├── skills/                     # 30+ pluggable skills (see catalog above)
├── screen_capture.py           # Screenshot helpers
├── browser_worker.py           # Background browser tasks
├── click_memory.py             # Screen-click coordinate memory
├── json_utils.py               # Crash-safe JSON read/write
├── setup_autostart.py          # Windows startup shortcuts
├── Jarvis.spec                 # PyInstaller build spec
├── JARVIS.ico                  # App icon
├── .env.example                # Documented configuration template
├── requirements.txt            # Core dependencies
├── requirements-optional.txt   # Skill-specific optional dependencies
├── CONTRIBUTING.md             # How to contribute
├── CODE_OF_CONDUCT.md          # Community standards
├── SECURITY.md                 # Security policy
└── LICENSE                     # MIT
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| **Rate limit errors** | Free-model limits kick in — switch `OPENROUTER_MODEL` in `.env` to another free model or wait a few minutes. |
| **Jarvis doesn't hear you** | Check internet, mic permissions (Windows Settings → Privacy → Microphone), and the mic index: `python -c "from speech import list_microphones; list_microphones()"` → set `MIC_DEVICE_INDEX` in `.env`. |
| **Phone can't connect** | Confirm same Wi-Fi, and that you clicked "Allow" on the Windows Firewall prompt for `server.py`. |
| **`OPENROUTER_API_KEY nahi mili`** | Ensure `.env` exists next to `config.py` and contains your key (`type .env` to verify). |
| **PyAudio install fails (Windows)** | `pip install pipwin && pipwin install pyaudio` |
| **Wake word never triggers** | Usually the wrong microphone — set `MIC_DEVICE_INDEX` as above. |
| **Voice sounds robotic / offline** | Edge TTS needs internet; the `pyttsx3` fallback is intentionally plain. Check `TTS_VOICE` with `edge-tts --list-voices`. |
| **A skill reports "package missing"** | Install its dependency from `requirements-optional.txt`; setup notes are in the skill's header comment. |

Full logs are written to `jarvis.log`.

---

## Known Limitations

Deliberate design decisions, documented for transparency:

- **No voice cloning / "real J.A.R.V.I.S. voice"** — the movie character's voice (Paul Bettany) is copyrighted, and cloning real people's voices is routinely misused for fraud and impersonation. The closest legitimate option is already built in: `TTS_VOICE=en-US-ChristopherNeural` (or `en-GB-RyanNeural`).
- **Not an antivirus** — `security_skill.py` performs heuristic checks (startup audit, unusual processes) only. It is not a replacement for Windows Defender or any trusted AV product.
- **No true multi-device sync** — state files are shared across processes on one machine, and phone/Telegram control works over LAN/internet. Real-time sync across independent devices would require a hosted backend and is a separate project.
- **Windows is the primary platform** — macOS/Linux run the core assistant, but several integrations (pywin32, startup shortcuts, registry) are Windows-only and skip gracefully.

---

## Contributing

Contributions are welcome — bug reports, docs, and new skills alike. Please read [CONTRIBUTING.md](CONTRIBUTING.md) for the development workflow and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before opening a pull request. The fastest way to extend Jarvis is a new file in `skills/`.

---

## License

Released under the [MIT License](LICENSE).

```
Copyright (c) 2026 Aditya Tripathi
```

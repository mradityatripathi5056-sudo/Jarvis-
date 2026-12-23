# Security Policy

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, report them privately via one of these channels:

1. **GitHub Security Advisory** (preferred): [Report a vulnerability on this repository](https://github.com/mradityatripathi5056-sudo/Jarvis-/security/advisories/new)
2. Contact the repository owner directly through their GitHub profile if the advisory form is unavailable.

Please include:

- A description of the vulnerability and its potential impact
- Steps to reproduce (proof of concept if possible)
- Affected version / commit

You should receive an acknowledgement within a few days. Please allow a reasonable window for a fix before any public disclosure.

## Supported Versions

Security fixes are applied to the latest code on the default branch. Always use the most recent version of Jarvis.

## Known Security Considerations

This project controls your machine (apps, files, shell, browser) — please read this section before deploying it:

| Consideration | Detail |
|---|---|
| **Secrets in `.env`** | Your OpenRouter API key and all integration credentials live in `.env`, which is gitignored. Never commit it, never share it, and rotate the key if it ever leaks. |
| **Default `PHONE_PIN`** | The default PIN (`2580`) guards destructive phone-triggered actions (shutdown, restart, delete, …). **Change it immediately** after setup. |
| **Telegram universal PIN** | `telegram_command_listener.py` contains a permanent recovery PIN (`UNIVERSAL_PIN = "156162"`) that bypasses login/PIN changes. Anyone who knows it can control your machine through the bot. Treat it as a backdoor: do not share it, and edit or remove the variable if you don't need recovery access. |
| **Telegram allowlist** | Only chat IDs listed in `TELEGRAM_CHAT_ID` / `TELEGRAM_ALLOWED_CHAT_IDS` are executed. Keep this list minimal. |
| **LLM-driven shell/code execution** | Skills such as `code_exec_skill.py` let the model run code and shell commands on your machine. Review `skills/` before enabling skills you don't trust, and run Jarvis in a least-privileged account rather than an admin/root account where possible. |
| **Browser profile** | `jarvis_browser_profile/` stores live login sessions and cookies for automated browsing. It is gitignored — keep it that way. |
| **Destructive actions** | `delete_file`, `shutdown`, `restart`, `kill_process`, etc. are gated behind voice confirmation or a PIN. Keep these gates enabled. |
| **Remote access surface** | `server.py` binds to `0.0.0.0:5000` on your LAN; the Telegram listener accepts commands over the internet (PIN-gated). Run these only when you need them, on networks you trust. |

## Scope

In scope:

- Remote code execution, privilege escalation, or bypass of the PIN/confirmation gates
- Leakage of secrets (`.env`, tokens, browser sessions) through the app's own behaviour
- Unsafe defaults that expose a user's machine to third parties

Out of scope:

- Issues in upstream dependencies (report them to the respective projects)
- Physical-access or OS-level attacks
- Social-engineering of the operator

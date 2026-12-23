# Contributing to Jarvis

Thanks for your interest in improving Jarvis! Contributions of all kinds are welcome — bug reports, documentation, translations, and new skills.

Please note that this project follows a [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold it.

---

## Where to Start

| Type of contribution | Where to look |
|---|---|
| **Report a bug / request a feature** | [GitHub Issues](https://github.com/mradityatripathi5056-sudo/Jarvis-/issues) |
| **Add a new capability (preferred)** | Create a file in `skills/` — no core changes needed |
| **Improve a core action** | `actions.py` (`ACTION_MAP`) + `brain.py` (`TOOLS_DEFINITION`) |
| **Fix a bug** | The relevant module (`brain.py`, `speech.py`, `gui.py`, …) |
| **Improve docs** | `README.md` and skill header comments |

---

## Development Setup

```bash
git clone https://github.com/mradityatripathi5056-sudo/Jarvis-.git
cd Jarvis-
python -m venv venv
# Windows:   venv\Scripts\activate
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
copy .env.example .env       # then add your OPENROUTER_API_KEY
python gui.py                # or: python main.py --text
```

Optional skill dependencies live in `requirements-optional.txt` — install only what your change needs.

---

## Writing a Skill

Skills are the safest way to contribute: they are auto-loaded and cannot break core modules.

1. Copy [`skills/example_skill.py`](skills/example_skill.py) to `skills/my_skill.py`.
2. Export exactly two things:
   - `ACTIONS` — a dict of `action_name -> function(params: dict) -> str`
   - `DOCS` — a plain-text block teaching the LLM when to call each action
3. Document setup in the file header: extra pip packages, required `.env` keys, API credentials.
4. Fail gracefully — if an optional dependency is missing, return a clear message ("`X` missing — install it with …"), never crash.
5. Add any new pip packages to `requirements-optional.txt` with a short comment.
6. Test manually:
   ```bash
   python main.py --text
   # try your command, verify the reply and the side effects
   ```

---

## Style Guidelines

- **Python 3.8+** compatible; follow the style of the surrounding code (4-space indent, descriptive names, type hints where the file already uses them).
- **Docstrings/comments:** the codebase uses a friendly Hindi/Hinglish comment style — match the tone of the file you edit so the project stays consistent.
- **No hardcoded secrets.** Everything configurable goes through `os.getenv()` in `config.py` and is documented in `.env.example`.
- **Keep the pipeline resilient.** Wrap risky operations in `try/except` and log to `jarvis.log`; one failing action must never crash the GUI/CLI/server.
- **JSON contract:** LLM-facing actions must keep the strict `{"actions": [...]}` format defined in `brain.py`.
- **Destructive actions** must be listed in `config.DESTRUCTIVE_ACTIONS` so they get confirmation/PIN gating.

---

## Pull Request Process

1. Fork the repository and create a branch from `main`:
   ```bash
   git checkout -b feature/my-improvement
   ```
2. Make focused changes — **one feature or fix per PR**.
3. Update documentation: `README.md`, `.env.example` (for new settings), and skill header comments.
4. Test at least the paths you touched:
   ```bash
   python main.py --text     # pipeline works
   python gui.py             # GUI still starts
   python server.py          # phone server still starts (if affected)
   ```
5. Open a PR with a clear description: what changed, why, and how you tested it.
6. Be responsive to review feedback.

---

## Reporting Bugs

Include as much of the following as you can:

- **OS and Python version** (e.g. Windows 11, Python 3.11)
- **Exact steps to reproduce**
- **Expected vs. actual behaviour**
- **Relevant lines from `jarvis.log`** (redact any keys or personal data first!)
- Your `OPENROUTER_MODEL` (not your API key!)

Security issues should **not** be filed as public issues — see [SECURITY.md](SECURITY.md).

---

## Feature Requests

Open an issue describing:

- The problem you're trying to solve
- How you imagine Jarvis behaving
- Whether it fits better as a **core action** or a **skill** (skills are strongly preferred when possible)

Thank you for helping make Jarvis better! 🚀

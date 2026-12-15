# ai-checker

Static AI-cadence checking for writing projects. `skills/ai-checker/SKILL.md` holds the backend-agnostic method; `scripts/ai_check.py` is a stdlib-first CLI dispatching to `scripts/backends/<name>.py` (documented in `resources/<name>.md`). Today it ships local MELD (`odeveloper/meld`); future backends add a module and resource without changing the method.

## Commands

```bash
# offline unit tests, from skills/ai-checker/
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests

# package check, from the package root
meridian -C "$PWD" mars check
```

Keep any venv outside `skills/ai-checker/` (Mars fails `mars check` on a `.venv/` inside a skill folder).

## Watching

- **First real `muse` / `writer` / `critic` pass:** agents use `p_ai` and `flagged_phrases` as re-read cues rather than chasing a threshold, skip cleanly in subagents when uninstalled, and ask with disk/RAM cost in interactive local sessions.
- **Cloud and sandboxed runs:** exit `2`/`3` stops the check with no retry loop or attempted PyTorch install.

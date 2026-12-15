# ai-checker

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

Static AI-cadence checker for Markdown drafts, shipped as a Mars skill package.

Ships one offline backend today: [MELD](https://huggingface.co/odeveloper/meld) (MIT, [paper](https://arxiv.org/abs/2605.06903)). Strips non-prose Markdown and reports the highest-scoring paragraphs with line numbers and `flagged_phrases`.

## Install

```bash
meridian mars add haowjy/ai-checker
meridian mars sync
```

The CLI never installs packages or downloads weights automatically. Local MELD setup (~4 GB weights + PyTorch, ~4–6 GB RAM): [skills/ai-checker/resources/meld.md](skills/ai-checker/resources/meld.md).

## Behavior

- **Read before editing.** Agents re-read flagged passages and keep clarity and voice intact even when a score stays high. Each backend documents what it checks (MELD scores surface phrasing distributions and cannot judge ideas or craft).
- **Safe across environments.** Subagents and ephemeral cloud containers skip when uninstalled; local interactive sessions ask before downloading (or print host commands when sandboxed).
- **Overrides.** Project rules go in `AGENTS.md` (backend choice, local-only, `ai-checker: off`); machine defaults (`backend`, `device`, `venv`) go in `~/.config/ai-checker/config.toml`.

## License

Apache License 2.0. See [LICENSE](LICENSE).

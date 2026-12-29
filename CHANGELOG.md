# Changelog

## [Unreleased]

## [0.1.2] - 2026-12-29

### Changed
- `ai-checker` is no longer listed in every chat (`model-invocable: false`). Agents that name it, and writers who run it, still can.

## [0.1.1] - 2026-12-15

- Fix Windows path separator comparison in `test_reexec_into_external_venv_and_status_codes`.

## [0.1.0] - 2026-12-14

### Added
- `ai-checker` skill and stdlib-first CLI (`scripts/ai_check.py`) with local MELD (`odeveloper/meld`) backend, Markdown prose extraction, per-paragraph `flagged_phrases`, and offline-by-default install/cache guards.

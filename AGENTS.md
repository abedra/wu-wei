# wu-wei agent guidelines

## Project context

Wu Wei is a keyboard-driven, GTD-style desktop task manager written in Rust
(edition 2024) with egui. It stores data in local SQLite, with optional AI
features (OpenAI or Anthropic), folder-based sync and Google Calendar.

- `src/app.rs`, `src/ui/`: layout and egui views; `src/state.rs`: app state and mutations.
- `src/domain/`: core types; `src/db/`: schema and repositories.
- `src/llm/`, `src/calendar/`, `src/sync.rs`: AI providers, Google Calendar, sync.
- `packaging/`, `scripts/`: installers and version bumping.

## Build and checks

- `make doctor`: check the toolchain (`rustc >= 1.85` and a C compiler).
- `make build`, `make run`: debug build, run the app.
- `make check`: what CI runs (`fmt-check`, `clippy`, `test`).
- `make fmt`: apply rustfmt.

## Pitfalls

- `make bump` commits and tags a release; with `PUSH=1` it also pushes. Pushing a
  `v*` tag publishes a GitHub release through `.github/workflows/release.yml`.
- `make run` opens the per-user database unless `WU_WEI_DB_PATH` or Settings says otherwise.
- The Makefile includes and exports `.env`, which may hold API keys. Never commit it.
- `make install-desktop` changes the current user's desktop entries or applications.
- `src/db/schema.sql` only shapes new databases; a new column on an existing table
  also needs a step in `migrate` in `src/db/mod.rs`.

## Maintaining agent instructions

This file is the shared repository guidance. Keep tool-specific instruction
files focused on loading or referring to these guidelines so that assistants
receive consistent instructions.

The full set of AI rules files is:

- `AGENTS.md`
- `CLAUDE.md`
- `GEMINI.md`
- `.github/copilot-instructions.md`
- `.amazonq/rules/project.md`
- `.aider.conf.yml`

Whenever asked to add or update AI rules files, cover the full set.

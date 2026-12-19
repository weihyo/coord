# coord

Cross-platform advisory coordination ledger, managed Git worktree integrator, and multi-project TUI dashboard for concurrent coding agents (`macOS`, `Linux`, and `Windows`).

## Entry Points

- Toolchain & dependencies: Rust `>= 1.100` (pinned via `rust-toolchain.toml`), Git `>= 2.38`. Dependencies are pinned in `Cargo.lock`.
- Source & tests: implementation in `src/`, embedded agent skill in `skills/coord/`, integration and TUI snapshot tests in `tests/`.
- Local verification: read-only checks via `make check`, formatting via `make fmt`, test suite via `make test`.
- Documentation: user overview in `README.md`, agent coordination protocol in `skills/coord/SKILL.md` and `skills/coord/references/`.

## Working Constraints

- Read relevant source, tests, and skill documentation before editing; scope changes strictly to the request and preserve unrelated edits.
- Keep `skills/coord/` in sync with CLI flags, JSON output contracts, and error codes; the directory is embedded into the `coord` binary at compile time and shipped in release archives.
- Keep checks and formatting separate. Review diffs after running `make fmt`; never auto-stage files.
- Update `Cargo.toml` and `Cargo.lock` together when changing dependencies; keep all dependencies pure Rust so cross-platform builds do not require system C libraries.
- Run `make check`, `make test` and `hk check --all` before committing or delivering changes, and report verified behavior alongside any environment limits.

## Contributions

For any change intended for commit, read [contribution-flow](.agents/skills/contribution-flow/SKILL.md) before starting. Keep the [pinned copy](.agents/contribution-flow.lock.json) unchanged between upgrades. Put project rules here.

- Target `main` by default. Write commits and PRs in English. Issues are optional. When one applies, reuse it and include `Closes #<issue>` in the commit and [PR template](.github/PULL_REQUEST_TEMPLATE.md).
- Compare CLI commands, flags, JSON schemas, exit codes, ledger and registry compatibility, migrations, worktree integration, TUI interactions and embedded `skills/coord/` contracts with the latest release for [the changelog](CHANGELOG.md).
- Before merge, require all three [CI](.github/workflows/ci.yml) jobs on the latest PR head: `ci / Rust (ubuntu-24.04)`, `ci / Rust (macos-15)` and `ci / Rust (windows-2025)`.

## Project Boundaries

- **Ledger compatibility**: `.agent-coordination/` uses Schema v1 (`active/`, `history/YYYY-MM-DD/`, `corrupt/`, `coordination.lock`). Read-only commands (`list`, `history`, `worktrees list`, `worktrees prune --dry-run`, `projects list`, `dashboard`) must never initialize `.agent-coordination/`, acquire write locks, or mutate files.
- **Cross-platform paths & locks**: normalize host filesystem paths with `dunce` so Windows never leaks `\\?\` verbatim prefixes into Git commands or ledger JSON; Repository scopes (`write_scopes`, `held_scopes`) are always `/` separated relative POSIX prefixes. Always lock `coordination.lock` / `registry.lock` rather than target JSON files, and update JSON atomically via temp file + sync + rename.
- **Git safety**: invoke host `git` directly after stripping repository-local `GIT_*` variables (`git rev-parse --local-env-vars`). Never run destructive Git commands (`reset --hard`, `clean`, `checkout -f`, forced `worktree remove --force`, or `branch -D`), and advance the target only by fast-forward. The CLI does not rebase task commits.

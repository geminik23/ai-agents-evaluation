# ai-agents-evaluation

This independent Rust project is designed to evaluate published releases of [ai-agents](https://github.com/geminik23/ai-agents) from an application's perspective. It distinguishes what the agent said, whether the runtime marked the task as complete, and whether the user actually received the requested outcome.

**Current status:** The repository contains a standalone Cargo workspace and a library skeleton. It does not yet include an evaluation runner, model integrations, or independent graders. The package version (`0.1.0`) is distinct from the first planned study target (`ai-agents` `1.2.0`).

## Verify the workspace

Use a Rust toolchain that supports Edition 2024 and Cargo resolver 3. Run these commands from the directory containing this repository's `Cargo.toml`. The current package has no external dependencies, so these checks require neither network access nor an API key.

```sh
cargo locate-project --workspace --message-format plain
cargo metadata --offline --locked --no-deps --format-version 1
cargo test --offline --locked
```

The first command should print the path to this project's `Cargo.toml`. The `workspace_root` field in the metadata should point to the same directory, even if this repository sits inside another checkout. The library currently has no tests. A successful `cargo test` verifies that the skeleton builds, not that a framework release or an agent has been evaluated.

## Study inputs and results

- Keep this repository's Git history, Cargo workspace, and `Cargo.lock` independent of any parent checkout. Keep `Cargo.lock` under version control.
- For release studies, pin exact registry versions rather than using local development paths. Verify the resolved dependency graph, enabled features, and executable identity.
- Separate reproducible synthetic inputs and checks from local outputs. The root directories `runs/`, `reports/`, and `observability_data/` are reserved for local output. Git ignore rules do not control access.
- Run each attempt in an isolated synthetic workspace. Keep development checkouts, credentials, protected reference answers, and results from other attempts out of the agent's reach.

## Project language

English is the official language of this project. Documentation, command-line messages, and evaluation reports are written in English. Multilingual studies retain task inputs and observed responses in their original languages.

See [AGENTS.md](AGENTS.md) for development and validation guidelines.

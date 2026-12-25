# copilot-league

A library of VS Code GitHub Copilot agents. Consuming projects add it as their `.github/` folder, so paths here drop the `.github/` prefix.

| Path | What it holds |
| --- | --- |
| `agents/` | Agent files and personas |
| `instructions/` | Instructions applied by file pattern |
| `agent-tools/` | Tools the agents run |
| `scripts/, tests/` | Checks on the library itself |

## Rules

- MUST keep the library for GitHub Copilot only: no other agent's rules, skills or hooks.
- MUST reach `main` by a pull request with every required check passing.
- MUST NOT commit a secret or key. The `secret-scan` workflow checks the whole history.

Enforcement: `git ls-files` shows agent content only under `agents/`, `instructions/` and `agent-tools/`, and the pull request checks pass.
Violation: STOP, move or remove the file, re-run the checks.

CORRECT: a new agent lands as `agents/<name>.agent.md`.

PROHIBITED: adding a `.cursor/` folder.

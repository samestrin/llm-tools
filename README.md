# llm-tools

> **Retired.** This repository is no longer developed. The tools it carried now live in separate repositories, each with its own release and install.

`llm-tools` was one Go module with three command-line tools — `llm-support`, `llm-filesystem` and `llm-semantic` — and their MCP servers. It has been split up. Nothing here is the current version of any of them, and no install instruction on this page tells you to install a binary from this repository.

## What to use instead

| Old (`llm-tools`) | Use instead | What changed |
|---|---|---|
| `llm-support` file, search, data and project commands: `catfiles`, `count`, `detect`, `discover-tests`, `git-changes`, `git-context`, `grep`, `highest`, `math`, `multiexists`, `multigrep`, `repo-root`, `runtime`, `stats`, `template`, `tree`, `yaml get`, `yaml set`, `yaml multiget`, `yaml multiset`, `json query`, `markdown headers`, `markdown section`, `markdown frontmatter`, `markdown tasks` | [`llm-data-axi`](https://github.com/samestrin/llm-data-axi) — binary `llm-data` | Same commands under the new binary name, with AXI output (TOON by default; `--json` and `--plain` for the other formats). `yaml` now has only `get`, `set`, `multiget` and `multiset`. `json` is now `json query`, and `markdown` is `markdown headers`, `section`, `frontmatter` and `tasks` (plus `codeblocks`). |
| `llm-support fetch`, `extract-links`, `extract-relevant` | [`llm-extract-axi`](https://github.com/samestrin/llm-extract-axi) — binary `llm-extract` | The commands that reach the network or a model. `fetch` is the direct HTTP tier; `extract-links` and `extract-relevant` keep their names. |
| `llm-support listdir` and all of `llm-filesystem` (`read-file`, `write-file`, `edit-block`, `list-directory`, `search-code`, …) | [`llm-filesystem-axi`](https://github.com/samestrin/llm-filesystem-axi) — binary `llm-filesystem` | `listdir` is now `list-directory`. The filesystem commands keep their names and are now 29 commands with AXI output. |
| `llm-semantic` (`search`, `index`, `index-status`, `index-update`, `memory …`) | [`llm-semantic-axi`](https://github.com/samestrin/llm-semantic-axi) — binary `llm-semantic` | The semantic search and memory commands keep their names. `callers`, `refs`, `code-search`, `docs-search`, `multisearch` and `collection` were added. |
| `llm-support` technical-debt and review commands: `td-filter`, `td-clean`, `group-td`, `td-stats`, `route-td`, `td-dedupe`, `diff-smell`, `review_direct`, `multi_review` | [`atcr`](https://github.com/samestrin/atcr) — binary `atcr` | `td-filter`, `td-clean` and `group-td` are `atcr debt filter`, `atcr debt clean` and `atcr debt group`; `td-stats` is `atcr debt dashboard`; `route-td` is `atcr debt filter --mode quick-wins` or `--mode backlog`; `td-dedupe` is `atcr dedupe` (and `atcr reconcile` merges duplicate findings before they reach the store); `diff-smell` is `atcr diff-smell`. Multi-agent review (`review_direct`, `multi_review`) is `atcr review` followed by `atcr reconcile`. |

The `llm-support` workflow and planning commands are not listed here yet, because their successor is not public. This table will name it when it is released: `init-temp`, `clean-temp`, `context …`, `args`, `plan-type`, `project-components`, `tier-classifier`, `epic-number`, `review_range`, `td-validate`, `td-matrix`, `format-td-table`, `parse-stream`, `discovery-validate`, `knowledge-audit`, `alignment-check`, `coverage-report`, `sprint-status`, `tdd-compliance`, `validate-risks`, `validate-plan`.

These `llm-support` commands were not carried over and have no replacement: `hash`, `toml`, `extract`, `transform`, `encode`, `decode`, `analyze-deps`, `partition-work`, `summarize-dir`, `validate`, `diff`, `report`, `deps`, `prompt`, `complete`, `foreach`, `categorize-changes` and `toon`. The `yaml` subcommands `init`, `list`, `delete`, `validate`, `push` and `pop` are also gone; `llm-data` keeps `get`, `set`, `multiget` and `multiset`. `prompt`, `complete` and `foreach` were the LLM orchestration commands, and no successor tool ships them; `complete` is dropped deliberately, not pending. `toon` was the standalone TOON reader; every successor reads and writes TOON itself, with `--json` where a non-TOON format is needed.

The pinned `llm-support` binary has 71 top-level commands. Every one of them is named in the table or in the list above.

Install a successor from its own repository. Each one documents its installer, its command reference and its release assets there.

## The last binary

Nothing in the Paperclip stack calls `llm-support` any more: `td-stats` reads technical-debt READMEs with `atcr debt filter`. The last `llm-tools` binary builds from [`bee4124`](https://github.com/samestrin/llm-tools/commit/bee4124384c1e407deacfe57962d82b2482718b7), `Add --axi TOON output to llm-semantic (#77)`. `main` has one later commit, `7802edf` (a fetch fix), and the latest release is `v1.8.3`.


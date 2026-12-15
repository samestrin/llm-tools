# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.9.0] - 2026-12-15

This is the final release. `llm-tools` is retired; the README lists the tools that replace it.

### Deprecated

- **The `github.com/samestrin/llm-tools` module is deprecated** — `go.mod` now carries a `// Deprecated:` comment, so `go get` and `go list -m -u` warn and point to the README.

### Fixed

#### llm-support

- **`fetch` renders through an authenticated proxy again** — Chrome rejects a proxy URL that carries `user:pass`, so every FlareSolverr render through an authenticated proxy (`FETCH_PROXY_URL`, `--proxy`, `--flaresolverr-proxy`) failed with `ERR_NO_SUPPORTED_PROXIES`. The credentials are now split out of the URL and sent as FlareSolverr's own `username`/`password` fields, so a credential-less relay is no longer needed. An unparseable proxy URL is passed through unchanged.
- **The TOON reader now uses the official codec instead of a hand-rolled value splitter** — `internal/support/toon/toon.go` carried its own quoting, escaping and delimiter handling, and `github.com/toon-format/toon-go` supersedes all of it. The header reader stays, because it must: toon-go's `parsedHeader` is unexported and `Decode` returns a `map[string]any`, so the declared field **order**, the delimiter and the declared row count are all unreachable from its public API — and all three are part of what `toon parse` and `parse-stream` emit. The duplicate-field guard stays for the same reason, since toon-go accepts a repeated column and silently keeps one. The array is **isolated** rather than forwarded, because toon-go decodes a whole document in one strict pass and three of its rules make that unusable here: an explicitly written comma delimiter is rejected outright though this repo has shipped payloads carrying one, a trailing block declaring more rows than it carries (atcr's paginated `help[]`) fails the whole document and takes the findings array with it, and a count that disagrees with the physical rows is an error in *either* direction, which cannot read atcr's paginated output at all. So the rows belonging to one array are collected here and toon-go receives a synthesized document carrying the physical count and a delimiter it accepts, with leading blank lines re-emitted so its error line numbers still point at the caller's file. Strict mode stays on, which keeps its row-width gate for free. What this fixes: a length marker (`[#2]`) now decodes, where the old reader ran `Atoi` over `"#2"` and failed. Five behaviours change as the price of deleting the splitter, each pinned by a test: an unquoted number loses its exact digits (`0.50` becomes `0.5`, `1e3` becomes `1000`) because the raw token is unreachable once toon-go has parsed it, unquoted padding is trimmed, an unknown escape is an error where the splitter kept it verbatim, an unquoted colon in a value is an error and is never silent, and a delimiter outside comma/pipe/tab is rejected because TOON defines no others. Quoting is the escape hatch for all of them, and atcr already quotes what matters. Values are projected back to strings at the `Document` boundary: `group_td` reads every cell with a discarded comma-ok type assertion, so a `float64` or `bool` reaching it renders an **empty table cell** with no error and exit 0, in a table written straight into `.planning/technical-debt/README.md`. Verified against binaries built from `main` and from the change: `toon parse` (plain and paginated), `parse-stream --format toon` and `group-td --format toon` are byte-identical.
- **`td-dedupe` pooled PROBLEM/FIX are now lossless** — `aggregateCluster` picked the *longest* PROBLEM and FIX across a cluster and discarded the rest. That is safe only when members restate one another; when two reviewers propose genuinely different remedies for the same issue, one remedy was dropped by character count rather than by merit. The preceding entry covers the *split* path (each `MemberRef` keeps its own values); it does not cover the **keep-merged** path, which is the common one — the model confirms "same issue", the pooled row is written, and the discarded remedy never reaches `.planning/technical-debt/README.md`. The loss is invisible, because the merged row still looks complete. Observed on a real reconcile (27 findings, 2 sources): all four merged clusters lost both the PROBLEM and the FIX of every non-longest member, one of them a concrete `Type it as a Literal of the two resolutions` remedy that afterwards survived only in an untouched atcr source file. Pooling now keeps each distinct value joined by `" // "`, dropping any value already contained in (or equal to, case-insensitively) a kept one so restatements do not inflate the cell. Order follows the line-sorted cluster order, so output stays deterministic. A test guards the separator against ever becoming `|`, the stream field delimiter, which would break both the pipe parse and the markdown table cell.

- **`td-dedupe` cluster members now carry their own fix and citation** — a `needs_review` cluster is handed back for the model to confirm or *split*, but each member exposed only `{reviewer, severity, problem}`. Every member's own FIX, CATEGORY, EST_MINUTES and FILE:LINE were pooled away in `aggregateCluster`, so a split had nothing to split with: it could only paste the one cluster-wide FIX onto every emitted row and cite the first member's line for all of them. Observed live as unrelated technical-debt rows sharing an identical FIX cell while describing different problems — three rows at a single `docs/registry.md` citation in one run. `MemberRef` now carries `file_line`, `fix`, `category` and `est_minutes` verbatim from the member row (CATEGORY through the same `normalizeCategory` as the modal vote), never back-filled from the pooled row — deciding what an absent value falls back to is the caller's judgment, and substituting one here would recreate the same artifact invisibly. The citation matters as much as the fix: a cluster spans ±tolerance lines and `td-validate` grounds on FILE:LINE, so a split that cited the first member's line mis-grounded the rest. Purely additive to the JSON; pooled-row semantics (longest PROBLEM/FIX, modal CATEGORY, max EST, first member's FILE:LINE) are unchanged.
- **`td-clean` no longer deletes sections whose rows are all `[-]`** — `hasCheckboxCell` carried its own list of markers and omitted `[-]`, so `removeEmptySections` read a section holding only unreproducible rows as empty and deleted it, destroying rows `isResolvedRow` had deliberately spared. Silent data loss, triggered whenever any other row in the file was `[x]` (the ordinary `/resolve-td --cleanup` and `/finalize-td` case). Recognition now comes from the shared state table, so a section is non-empty if it holds a row in any known state. Genuinely empty sections are still removed and the byte-identical no-op guarantee is unchanged.
- **`td-stats` no longer drops the first rows of a table that has no header** — any `|` line following a non-table line was treated as a header and skipped unconditionally. A headerless table therefore lost its first row, and with no cell named `Severity` the severity column stayed unset, so the rows after it were dropped too — reported as a smaller backlog rather than as a parse failure. A row carrying a checkbox cell is now data, always; header rows still supply the severity column by name, and tables without one auto-detect it from the row (standard severities; a non-standard severity still needs its header row to name the column).
- **`td-validate` skips `[-]` rows alongside `[x]`** — both states are closed, and neither has anything left to ground. Validating them reported `file_missing` for paths already settled, burying the open rows a caller is looking for.

### Added

#### llm-support

- **`--axi` extended to `llm-semantic`, completing the flag across all three CLIs** — this CLI had no output choke point at all: 23 sites built their own JSON encoder across 8 files, with only 6 of them behind a named helper. All 23 now route through one `emitJSON`, and the flag was registered **only after** that was true — a persistent flag is accepted by every command, so registering it earlier would have shipped commands that silently ignored it. The helper carries both variations the call sites actually used, because collapsing either would have changed output: a **writer**, since `refs.go`'s `writeCallersJSON`/`writeRefsJSON` take an `io.Writer` rather than writing to stdout; and an **indent choice**, since `index-status`'s "index not found" and "embedder offline" branches emit *compact* JSON (they build the encoder inline with no `SetIndent`, unlike the other 21) — routing those through an indenting helper would have silently reformatted `--json` output that consumers already parse. Routing the emit sites turned out to be necessary but not sufficient: those sites sit behind `if jsonOutput` gates, and with only the sites converted, `llm-semantic index-status --axi` still printed human text. All 19 gates now admit the flag. That defect was caught by running the binary — the unit test covering it passed, because it drove `runIndexStatus` with `jsonOutput` hardcoded true, a path `--axi` alone never takes. Unlike `llm-support`, this package needs no reset helper: it builds a fresh command tree per invocation via `RootCmd()`, and `BoolVar` writes the default at registration, which a probe confirmed returns the bound variables to false. Verified byte-for-byte against a binary built before the change, including the compact path. Reviewers then found the same mistake one layer further out, and it was the more serious half: opening the *emit* gates left the surrounding **text** gates — progress prints, probe messages, TTY escape sequences, trailing newlines — still keyed on `--json` alone, so `llm-semantic index --axi` would have emitted thousands of ANSI-escaped progress lines to stdout ahead of the TOON payload, and `index-update --axi` its status text ahead of (or, on the lock-skip path, *instead of*) the document. Unparseable output at exit 0. All 10 such gates now test both modes, with the opposite polarity to the emit gates (`&& !GlobalAXIOutput`, since they guard prose rather than payload) — getting that backwards would have suppressed normal output instead. It cannot be reproduced in a unit test, because reaching those gates needs a real index and therefore a live embedding API, so the guard is structural: a test walks the package source and fails on any `jsonOutput` gate that does not also admit AXI — the same technique that caught the emit sites, one level up. Two related issues are deliberately **not** fixed: `collection delete`'s confirmation prompt and abort messages go to stdout guarded only by `--force`, so they contaminate `--json` exactly as much as `--axi` (pre-existing, and correcting it would change `--json` output); and field parity is verified only on `index-status`, the one command reachable without an embedding API.
- **`--axi`, an opt-in TOON output mode on `llm-support` and `llm-filesystem`** — the same data `--json` emits, encoded as TOON via `github.com/samestrin/go-axi` over `toon-format/toon-go`. Default output is unchanged, verified byte-for-byte against binaries built from the previous commit across text, `--json` and `--json --min` on both CLIs. The value is encoded through its **JSON projection** rather than handed to the encoder directly, because toon-go does not fall back to the `json` struct tag — probed against the pinned version, a result struct encodes to its Go identifiers (`Count`, `Rows{File,Line,Match}`), and every result type here carries only `json` tags, so a direct encode would have published Go field names as the column contract for sixty-odd commands. go-axi sanitizes before encoding, which is load-bearing rather than cosmetic: toon-go *errors* on a raw control byte instead of emitting it, so without sanitizing a command would fail outright on a filename or matched line carrying an escape sequence. `--axi` wins when combined with `--json`; `--min` is deliberately not applied on top, since TOON is already the dense encoding and abbreviating its keys would publish a second, undocumented column contract. Reaching every command took two mechanisms: `output.New` adopts a package default, so all 59 formatter-based commands gained the flag untouched, and the 24 places that print JSON by hand — `yaml` (14), `context` (6), `math`, `plan-type`, `git-changes`, `epic-number` — each got an explicit branch. Three of those 24 were found by reviewers after a first pass looked complete: both dry-run previews and `yaml list` on a scalar prefix return *before* the branch that was added to their command, so they accepted `--axi` and printed ordinary text. (`yaml list PREFIX` on a scalar ignores `--json` in exactly the same way; that is a pre-existing bug and is deliberately **not** fixed here, because correcting it would change `--json` output.) Large integers survive: projecting through JSON decodes every number to `float64` and silently rounds anything past 2^53, so `--json` printed `9007199254740993` while `--axi` printed `9007199254740992` — the two flags disagreeing about the data. `json.Number` alone does not fix it (go-axi re-parses it back into a number), so only the out-of-range values are carried across verbatim, which is what toon-go does natively when it encodes a large `int64`; ordinary numbers stay numeric so `--axi` keeps matching `--json` for the common case. That second half matters because `--axi` is a *persistent* flag: every command accepts it, so a command that ignored it would emit its ordinary output while reporting success, and a consumer parsing TOON would get text with no error and exit 0. Each hand-rolled site was verified by a check that asserts every `if jsonOutput` chain has an AXI guard above it — a check that caught one missed chain (`yaml pop`) that a count-based audit had reported as covered. `llm-semantic` was deliberately left out of **this** change: it has no output choke point and 23 scattered encoder call sites, so it followed separately rather than shipping a flag that works on some of its commands and not others — see the entry above, which completes it.
- **Exit code 2 for a malformed invocation, across all three CLIs** — an unknown flag, an unknown subcommand, a missing required flag and an unparseable flag value now exit `2` (`goaxi.ExitUsage`) instead of `1`. The distinction is what lets a caller that cannot read the message decide whether retrying is worthwhile: a typo in a flag name and a missing file were previously indistinguishable. cobra exports no typed error for any of these, so the classifier matches text, and every string it matches was captured from cobra v1.8.0 itself rather than written from memory — a test pins the exact wording so an upgrade that rewords one breaks the test instead of silently downgrading every usage error back to `1`. Genuine runtime failures stay `1`, including errors whose prose happens to mention a flag or a command. `llm-support` and `llm-semantic` needed no code change, since both already route through `PrintError`; `llm-filesystem` is wired at its `Execute` and gets the exit code **only** — it is a port that prints nothing at all for a usage error today, so classifying the status is additive while starting to print a message would not be.
- **`toon parse` reads a TOON document of any shape, via `--shape auto|tabular|document`** — the reader was tabular-only, which is correct for the atcr findings payload it was written for and useless for everything else. `llm-filesystem-axi get-file-info` emits a flat object of scalars with no array anywhere and did not decode at all (`toon: line 1: header has no [`); `list-directory` emits an array with a `total` sibling, which decoded and then silently dropped the total, so a capped listing was indistinguishable from a complete one. A payload whose first non-blank line does not open a tabular array now emits `{"shape":"document","value":...}` with its values typed — a size stays a number, a flag stays a boolean — because nothing consumed this shape before and there is no string contract to preserve. Tabular output is byte-identical and gains no `shape` key, not even an additive one: those bytes are piped straight into other tools by the cadence skills, so absence of `shape` is what means tabular. The shape is chosen **syntactically**, from the first line, never by attempting a tabular decode and falling back on failure — a fallback turns a garbled findings payload into a document full of junk, silently, with exit 0. `--shape tabular` refuses a non-tabular payload outright rather than downgrading it, which is what a skill piping `atcr report --format axi` should pass; auto-detection is the convenience, that refusal is the guarantee.
- **`[-]` (unreproducible) as a first-class checkbox state** — closed without a fix, counted separately from resolved: nothing was changed, so folding the two together overstates what the work closed. Previously these rows were dropped from every count, and a table whose rows were *all* `[-]` had no detectable checkbox column and vanished entirely. `Total` now counts every state. `td-stats` and `td-clean` expose an `unreproducible` field; `td-clean` keeps `[-]` rows (only a fix retires a row).
- **Opt-in state columns** — the `Unreproducible` column and its `**Unreproducible Items:**` summary field appear only in files that actually use `[-]`, so a README on the original three states renders byte-identically. Separator width is derived from the heading, so the table cannot go ragged as columns are added.
- **One shared checkbox-state table** (`internal/support/commands/checkbox_states.go`) — every command asked "is this a checkbox?" and "which state?" with its own literal switch, and those switches had drifted apart; both bugs above are that drift. Adding a further state (e.g. `[_]`) is one table entry plus one count field. `td-filter`, `td-matrix` and `group-td` still read the checkbox positionally and select with `!= "[ ]"`, which excludes every closed state correctly — now pinned by test, with the inconsistency recorded as a follow-up.

## [1.5.0] - 2026-06-14

### Added

#### llm-support

- **`diff-smell` command + `llm_support_diff_smell` MCP tool** — scans a unified diff (a `--diff` file, or a commit via `--repo`/`--rev` through `git show`) for over-simplification / reward-hack fingerprints: a "fix" that touched only tests (`test_only`, HARD), a test that dropped assertions without replacing them (`weakened_assertion`, HARD), or an added line that suppressed a linter/type-checker (`suppression`), swallowed an exception (`empty_catch`), or stubbed a body (`stub_body`) — all SOFT. Returns `{files, smells, summary}` with `summary.verdict` = `hard` (force review) / `soft_only` (adjudicate) / `clean`. Deterministic and model-independent — the over-simplification gate for `/resolve-td`, the inverse of its existing too-complex `SAFE_SCOPE` check, so a weak model can't approve its own narrow patch. Precise test/impl path classification (e.g. `latest_test_results.go` is impl, not a test); suppression tokens are matched only on genuinely-added lines.

## [1.4.0] - 2026-06-14

### Added

#### llm-support

- **`knowledge-audit` command + `llm_support_knowledge_audit` MCP tool** — audits a `.knowledge/` directory for frontmatter drift and stale code references. Per entry it reports schema conformance against the canonical 10-key frontmatter (missing/unknown/aliased keys; soft fields `question`/`tags` flagged `needs_input`) and drift against the codebase (git-derived `created` date, age, whether each cited file still exists and how many commits touched it since capture, and unfilled `[from context]`-style placeholders), plus a per-entry `flags` array (`code_changed_after_capture`/`dangling_ref`/`incomplete`/`needs_input`) marking entries that warrant model review. Read-only by default; only non-clean entries are enumerated (all are counted in `summary`) so a healthy KB returns a tiny payload. With `--repair-schema` it deterministically normalizes frontmatter — rename aliases (`date`→`created`), fill bookkeeping defaults, derive `created` from the entry's git first-add date, derive `files` from body code citations, synthesize a missing `id`, infer `type` from the filename — **preserving the entry body byte-for-byte, the filename, and any existing id**, and never inventing `question`/`tags`. Repair is idempotent and surfaces write failures rather than silently skipping. Backs the new `/knowledge --audit` skill mode. Validated on a 183-entry KB: 118 repaired with zero body changes; second run a no-op.

## [1.3.1] - 2026-06-13

### Fixed

#### llm-support

- **`review_direct` dropped every compliant reviewer's findings.** Its TD extractor (`extractTDLines`/`countTDLines`) only collected pipe rows that appeared after a literal `TD_STREAM` sentinel line — but the reviewer prompt never asks for that sentinel (its example is a bare `SEVERITY|...` row). Reviewers that obeyed the prompt (e.g. greta, otto) had their findings written to `review.md` while `td-stream.txt` was left empty and `multi-review-summary.json` reported `totalFindings: 0`, so `/reconcile-code-review` merged nothing. Extraction is now severity-anchored (shared with the openclaw path via `multireview.ExtractTDLines`): any `CRITICAL|HIGH|MEDIUM|LOW`-prefixed pipe row is a finding, no sentinel required. Also fixed a latent bug where legacy 5/6-column rows never received the REVIEWER column, and added a guard against double-appending the agent name to rows that already name their reviewer.

### Changed

#### llm-support

- **Hardened the `review_direct` reviewer prompt** to force pipe-only output — emit only finding lines (no prose, preamble, summary, markdown, or code fences), one finding per line, and nothing at all when there are no issues. Prevents weaker models from returning long prose reviews with zero parseable findings (one reviewer previously emitted 117KB of prose).

## [1.3.0] - 2026-06-13

### Added

#### llm-support

- **`td-dedupe` command + `llm_support_td_dedupe` MCP tool** — clusters technical-debt findings from multiple reviewer streams by `(file, line ±tolerance)` and merges each cluster deterministically (REVIEWERS dedup-union, SEVERITY max, CATEGORY modal, EST_MINUTES max, CONFIDENCE = HIGH for ≥2 distinct reviewers / LOW for untrusted-only, severity-disagreement annotation). Multi-item clusters are flagged `needs_review` with their members so the model only adjudicates the "same issue?" merge — the single semantic step. Normalizes legacy 5/6/8/10-column stream widths and surfaces malformed rows in `summary.skipped`. Replaces the in-model clustering/merge in `/reconcile-code-review`.
- **`tier-classifier` command + `llm_support_tier_classifier` MCP tool** — assigns packages to documentation tiers (critical/important/pattern/utility/skip) via the deterministic Passes 1–3 from `/init-documentation`: exact `packages` config match, ordered glob `patterns` (`path.Match`), then `categories` keyword-contains. First match wins within a pass; earlier passes take precedence. Returns the assigned map, the `unassigned` list (left for the model's Pass 4 ecosystem-convention judgment), and per-pass counts. Config `patterns`/`categories` accept ordered lists or maps (most-specific-first).

## [1.2.0] - 2026-06-13

### Added

#### llm-support

- **`td-filter` command + `llm_support_td_filter` MCP tool** — deterministically selects unchecked rows from a technical-debt README by `/resolve-td`'s filter criteria (mode quick-wins/backlog/all, severity, confidence, group, section focus, max) and returns only the matching rows plus a summary (per-filter excluded counts, the `--group` write-scope, focus-match count, and any rows skipped for unparseable Est Minutes). Replaces the in-model table parse-and-filter step so the full README never enters the model's context. The pipeline mirrors `/resolve-td` exactly: focus → unchecked-only → mode threshold (`<30` / `30..2880` / all) → group (+ write-scope computed before `--max`) → severity → confidence → max (first N in source order). Tolerates legacy 8-column and current 11-column rows; excludes legacy rows with no Confidence column when `--confidence` is set; includes a data-loss accounting guard.

## [1.1.0] - 2026-06-12

### Added

#### llm-support

- **`review_direct --exclude` glob path exclusion for self-serve diffs** — paths matching the exclude globs are dropped from the generated diff (via git `:(exclude)` pathspecs) before reviewers see it, so planning/tracking artifacts that read like reviewer output (the technical-debt README) or carry no reviewable logic (CHANGELOG churn) no longer pollute reviewer findings. The `:(top)` magic keeps the diff repo-root-anchored, so the whole repository is covered regardless of the process cwd.
- **Built-in default excludes `.planning/**` and `CHANGELOG.md`** — applied unless overridden. A non-empty `--exclude` (or `review.direct.exclude_globs` in config) replaces the default list rather than adding to it; `--exclude=''` disables exclusion and reviews every file. Precedence is flag > config > built-in default.
- **Exclusion reporting** — the self-serve `diff:` line reports how many files were excluded and which globs were active; when every changed file is excluded, the resulting empty diff is a hard error that names the exclusion as the cause. Excludes are inert for a pre-computed `--diff-file` (used verbatim).

## [1.0.0] - 2026-06-11

Fixed the `review_direct` fan-out failure where every agent — cloud and local alike — died at ~482s with `Client.Timeout exceeded while awaiting headers` on large diffs (12/12 agents failing). Three layers shipped: correct timeout propagation, streaming with stall detection, and a per-agent context-window guard.

### Fixed

#### llm-support

- **`review_direct` agents are no longer killed by a hardcoded 120-second per-attempt HTTP timeout** — the per-agent `timeout_secs` budget now governs the whole request via the context deadline, so long review generations run to completion within their configured budget.
- **Timed-out LLM API requests are no longer retried** — a timeout is deterministic for a given prompt, and each retry re-sent the full prompt (forcing the backend to repeat the entire prefill). Timeouts now fail fast across all `pkg/llmapi` consumers; transient network errors (connection refused/reset, DNS) remain retryable.

### Added

#### llm-support

- **SSE streaming for `review_direct` reviewer calls** — headers arrive immediately instead of after the full generation, replacing the whole-response timeout with a stall detector. Liveness is byte-level: any received bytes (keep-alives included) count. Gateways that ignore `stream: true` fall back to plain-JSON parsing transparently.
- **`idle_timeout_secs` per-agent registry field** — maximum gap between stream activity (default 120s); raise it for slow-prefill backends that emit nothing while prefilling.
- **`context_window` per-agent registry field with pre-flight guard** — agents whose estimated prompt tokens (bytes/4) exceed their window are skipped in milliseconds with status `skipped` and a cause-naming error instead of timing out (vLLM) or silently reviewing a truncated diff (llama.cpp). The agent's `fallback` is still tried, so a larger-window backup can pick up the review. Agents without the field behave as before.
- **`skipped` reviewer status** — `multi-review-summary.json` and per-agent `status.json` now distinguish `ok` / `failed` / `timeout` / `skipped`, with error strings naming the actual cause.
- **Registry agent field documentation** — `docs/llm-support-commands.md` now documents `timeout_secs`, `idle_timeout_secs`, `context_window`, and the fallback semantics for `review_direct`.

*Shipped via /execute-epic (epic 1.0)*

## [Unreleased]

### Fixed

#### llm-support

- **Registry fallback references validated at load time** — `LoadRegistry` now rejects an agent whose `fallback:` names an undefined agent (the production failure mode: `bob2` fell back to `bob-backup` while the defined backup was `bob2-backup`, surfacing as "agent not found" only AFTER the primary burned its full 8-minute timeout). Fallback chains are walked fully, so cycles (`a -> b -> a`, which would recurse forever at invoke time) are rejected too. Also removed the doubled "agent not found: agent not found:" error wrapping in the fan-out fallback path.
- **Empty-diff silent false pass in `review_direct` and `multi_review`** — an empty diff (typical cause: the branch is already merged, so `merge-base HEAD main` == HEAD) previously flowed through to reviewers, who "succeeded" with zero findings. Both commands now exit 1 with actionable guidance steering to `review_range` / `--merge-commit`. `multi_review` additionally fails fast locally BEFORE the bundle/ship round trip when auto-resolution detects an empty range; `review_direct` rejects zero-byte and whitespace-only `--diff-file` inputs.

- **`group_td` global group numbering across README sections** — group numbers across all active sections in a `--output-file` README are now globally unique, so `/resolve-td --group=N` targets exactly one set of rows. Previously, each invocation numbered its new section 1, 2, 3, ... independently, producing collisions: a README with sections from sprints A and B would each have group 1, 2, 3, and `/resolve-td --group=2` would process items from both — causing file-edit conflicts when running parallel sessions.
  - When `--output-file` is given and the file exists, `group_td` scans existing sections, finds the highest active group number (a group is **active** if at least one of its rows is `[ ]`), and starts the new section's numbering from that max + 1.
  - **New `--renumber` flag** rewrites an existing `--output-file` so every active group has a globally unique number. Inactive sections (all `[x]`) keep their original numbers — completed history isn't rewritten.
  - `parseTableRowForGroupState` and `scanExistingActiveGroupNumbers` helpers are reusable for future tooling that needs to reason about active groups.
  - Backward compatible: a fresh README (no existing file) still numbers from 1 as before.

### Added

#### llm-support

- **`review_direct --sprint-plan` scope flag** — parity with `multi_review`: the sprint plan (or epic file) content is injected into reviewer prompts as a SCOPE CONSTRAINT block so direct-provider reviewers scope findings to the sprint's work items instead of falling back to diff-touched-line scoping. The block is placed before the embedded diff (instructions after a large inline diff are easy for models to miss). Semantics match `multi_review`: a missing file is silently ignored; an unreadable file warns and continues unscoped; `--task-message` is a full override that suppresses the block. The scope-block builder and sprint-plan reader are now shared helpers (`internal/support/commands/sprint_plan.go`) used by both commands, and whitespace-only plan files are treated as no plan in both (a blank scope block would instruct reviewers to suppress every finding).
- **`review_range` command + `llm_support_review_range` MCP tool** — deterministic git review-range resolution: `--merge-commit <sha>` → `sha^..sha` (true merges AND squash commits), explicit `--base`/`--head`, or merge-base of HEAD against the auto-detected default branch (`origin/HEAD`, then `main`/`master`/origin variants). Reports base/head SHAs, commit/file counts, and `empty: true` with guidance when there is nothing to review (exit 0 by default; `--fail-on-empty` for shell chaining). Backed by the new `internal/support/gitrange` package shared by all three review commands.
- **`review_direct` self-serve diff** — `--repo`/`--base`/`--head`/`--merge-commit` as an alternative to `--diff-file`: the range is resolved via gitrange, the diff is computed locally and written to `<output-dir>/diff.txt`, and empty ranges hard-fail before any provider call.
- **`multi_review` optional `--base` + new `--merge-commit`** — when `--base` is omitted the range is auto-resolved locally and resolved SHAs (not branch names) are sent to the remote, since the bundle clone may not carry local branch refs. Explicit `--base` behavior unchanged.
- **`--config` flag for `review_direct` and `multi_review`** — optionally read `review.direct.*` / `review.multi_agent.*` keys from a `config.yaml` (the same keys the `/execute-code-review` skill previously plumbed by hand). Precedence: explicit flag > config > built-in default. Lists accept YAML sequences or CSV strings; ints accept numeric strings.
- **`multi_review` per-agent prompt template loader** — externalizes the task message sent to each reviewer to disk-based markdown templates so per-model prompts can be tuned without rebuilding the binary. Lives under `~/.llm-tools/multi-review/prompts/`, populated by the `claude-prompts` sync script (`update-prompts.sh`).
  - Fallback chain (per agent invocation): `--task-message` CLI flag → `<dir>/<agent>.md` → `<dir>/_base.md` → hardcoded `buildDefaultTaskMessage` (today's behavior, last resort).
  - Templating: Go `text/template` with `PromptVars{DiffPath, DiffBytes, DiffLines, DiffMB, LargeDiff, BaseRef, HeadRef, RemoteRepo, AgentName}`. `LargeDiff` is pre-computed (`DiffBytes > 1_000_000`) so templates can use `{{if .LargeDiff}}...{{end}}` for the directive >1MB workflow.
  - Resilient: missing dir, missing files, broken template syntax, OR template execution errors all silently fall through to the next layer. A single broken per-agent file never crashes the run.
  - Path-traversal safe: agent name is collapsed via `filepath.Base()` before joining with the prompts dir.
  - Test override: `LLM_TOOLS_MULTI_REVIEW_PROMPTS` env var bypasses the default `~/.llm-tools/...` path. Intended for tests; no CLI flag.
  - Backward compatible: fresh installs that haven't run `update-prompts.sh` see no behavior change — the hardcoded fallback still produces today's task message.

### Fixed

#### llm-support

- **`multi_review` distinguishes aborted reviewers from clean-with-no-findings** — when openclaw aborts an agent before it produces a review (e.g. tool-call ceiling, per-turn time limit), the response carries `Aborted=true`. Previously this surfaced as `status: ok` with `tdLineCount: 0`, indistinguishable from a reviewer that ran cleanly and found nothing. Now aborted reviewers report `status: aborted` with an explanatory error message, and don't count toward `okCount`. If ALL reviewers abort, the run exits non-zero (treated like all-fail).

- **`multi_review` task message: directive large-diff workflow** — for diffs >1MB, replaced the soft "if your context budget is tight" hint with a REQUIRED workflow: (a) `git diff --stat` first, (b) pick at most 10 files (largest + security-sensitive paths), (c) per-file `git diff` only on picked files, (d) hard tool-call budget of 15 with a 20-call ceiling. Observed in production that the soft hint failed to redirect reasoning models like `kimi-k2.6-coding` away from exhaustive exploration — kai made 148 tool calls on a 1.2 MB diff and never produced findings.

### Changed

#### llm-support

- **`multi_review` td-stream.txt output is now 8 columns** — unified format across the whole code-review pipeline (Claude Phase 5, multi_review pool, sprint-capture pre-seed):

  ```
  SEVERITY|FILE:LINE|PROBLEM|FIX|CATEGORY|EST_MINUTES|EVIDENCE|REVIEWER
  ```

  Previously the binary emitted 6 columns (`SEVERITY|FILE:LINE|PROBLEM|FIX|CATEGORY|REVIEWER`). The new format pads two additional fields — `EST_MINUTES` and `EVIDENCE` — both empty for openclaw output since reviewers don't currently produce those values. This matches the schema written by Claude `/code-review` Phase 5 and `/code-review` Step 10 pre-seed, so reconcile sees identically-shaped per-source rows from every writer.

  - New `padTo7Columns` helper pads inbound openclaw 5-col prose lines to 7 columns before appending the agent name as REVIEWER.
  - `MergeStreams` header comment updated to document the 8-col contract.
  - Reviewer task message updated to instruct escaping literal `|` characters as `/` (same convention already used by Claude writers).
  - `reconcile-code-review` (in `claude-prompts`) recognizes the 8-col format as its primary schema while continuing to tolerate legacy 5/6/10-col rows on disk via a compat shim — so old `td-stream.txt` files from previous sprints still parse correctly.

### Added

#### llm-support

- **`multi_review` subcommand** — fan out a code review across multiple openclaw reviewer agents.
  - Bundles a local git repo, ships it to a remote host running `openclaw-gateway` via scp, invokes one or more named reviewer agents in parallel (or in an opt-in serial lane for shared-quota providers), and collects each reviewer's TD findings.
  - Output layout under `--output-dir`:
    - `raw/<agent>/{review.md, td-stream.txt, status.json, response.json}` — per-reviewer artifacts.
    - `td-stream-all.txt` — merged pipe-delimited findings with reviewer attribution appended as a column.
    - `multi-review-summary.json` — per-reviewer status (ok/failed/skipped), counts, durations, partial flag.
  - Two-lane execution via `--reviewers` (parallel) and `--serial-reviewers` (sequential after parallel) for cases where some reviewers share a rate-limited provider.
  - Failure semantics: bundle/ship failure hard-stops; per-reviewer failure is recorded and other reviewers continue; all-reviewers-fail exits non-zero.
  - Designed to be invoked by `/code-review` Phase 5 when `review.mode: multi` is set in `.planning/.config/config.yaml`.

#### group_td

- **`REVIEWERS` and `CONFIDENCE` columns** — feature-flagged trailing columns rendered only when at least one input row carries a non-empty value, following the existing `SOURCE` column pattern.
  - `REVIEWERS` stores comma-joined agent names from `multi_review` (e.g. `bruce,greta`). Rendered with a space after each comma in the table cell.
  - `CONFIDENCE` is the dedupe-time computed score (`HIGH` = 2+ reviewers, `MEDIUM` = single reviewer or severity disagreement, `LOW` = single reviewer flagged as untrusted).
  - Backwards-compatible — callers that don't pass these via `--headers` see no change in output.
  - Internal: markdown header + row writers refactored to assemble cells dynamically.

### Fixed

#### llm-support

- **`yaml.parseNumber` preserves version-like strings** — values whose float representation would lose information (e.g. `"4.30"` → `4.3` → `"4.3"`) now stay strings. Only coerces to float when the value round-trips through YAML marshal back to the exact input.

- **`multi_review` reviewer diff visibility** — production runs revealed that reviewer agents (especially weaker models) hallucinate "clone missing" / "ref not found" failures rather than running `git diff <base>..<head>` themselves. The fix pre-computes the diff on the remote and writes it to `<workdir>/diff.txt`; reviewers' task message now tells them to `cat` that file rather than navigate the repo and invoke git.
  - New `PreComputeDiff` helper in `internal/support/multireview/diff.go` runs `git -C <repo> diff <base>..<head> > <work>/diff.txt && wc -c && wc -l` in a single SSH round-trip; returns the diff path plus size/line counts for the task message header.
  - `runMultiReview` calls it after `ShipBundle` returns and hard-stops on failure before any reviewer is invoked.
  - Rewritten task message includes the diff path, size, line count, an anti-hallucination clause (do NOT report "clone failed" unless `ls` proves it), and a `--stat` hint when diff size exceeds 1 MB.
  - **`--base` is now required** — working-tree mode is intentionally unsupported (it produced the failure mode this fix exists to prevent).
  - **`--per-reviewer-timeout-seconds` default bumped 600 → 1200** — production observation: Greta and Dax timed out at 600s on a real sprint. Aligns with the existing `--timeout-seconds` (total) default.

- **`multi_review` writes the clone and diff INSIDE the gateway container** — empirical smoke test against a real sprint revealed the previous fix still failed in practice: the `openclaw-gateway` container has no `/tmp` bind mount, so `ssh mkdir`, `scp`, `git clone`, and `git diff > diff.txt` all landed on the host's `/tmp`, which the container's overlay `/tmp` could not see. Reviewers ran `ls -la <diffPath>` and got "No such file or directory" — every multi-reviewer run since the subcommand shipped has been reviewing either stale orphan clones or nothing.
  - New `ContainerExec` helper in `internal/support/multireview/container.go` mirrors `SSHRun` but wraps `ssh <host> -- docker exec <c> sh -c "$(echo <b64> | base64 -d)"`. Base64 round-trip removes all quoting concerns for arbitrary commands.
  - `ShipBundle` now runs a 5-step pipeline (was 3): `docker exec mkdir` (container workdir), `ssh mkdir` (host staging scp landing pad), `scp` (bundle to host staging), `docker cp` (bundle into container), `docker exec git clone` (inside container). `ShipBundleParams` gains `GatewayContainer` (defaults to `openclaw-gateway`) and `HostStagingDir` (required).
  - `PreComputeDiff` runs its inner `git diff > diff.txt && wc -c && wc -l` pipeline via `docker exec` inside the container. `PreComputeDiffParams` gains `GatewayContainer`.
  - `runMultiReview` cleanup is now two-stage: `docker exec rm -rf <container workdir>` and `ssh rm -rf <host staging>`. Both honor `--skip-cleanup`.
  - `ShipBundleResult.RemoteRepoPath` now returns a container-local path. `RemoteBundlePath` was renamed to `HostStagingBundlePath` since the bundle on disk lives on the host, not the container.

## [1.8.2] - 2026-01-27

### Fixed

#### llm-semantic

- **Threshold filtering with reranking** - When reranking is enabled and user provides `--threshold` but no `--rerank-threshold`, the threshold is now applied after reranking:
  - Previously: threshold was ignored when reranking, returning all results regardless of score
  - Now: `--threshold 0.5` correctly filters out results scoring below 0.5 after reranking
  - This makes threshold behavior intuitive regardless of whether reranking is enabled

- **JavaScript/TypeScript chunk size limits** - Reduced maximum chunk size to prevent exceeding embedding model context limits:
  - JS/TS chunks now limited to 1500 characters (~750 tokens)
  - Prevents "dimension mismatch" errors from truncated embeddings
  - Large functions are truncated at line boundaries with `// ... truncated` marker

### Changed

#### llm-semantic

- **Generic code chunk size** - Reduced default from 2000 to 1500 characters for better compatibility with models that have 2048-token context limits

## [1.7.0] - 2026-01-23

### Added

#### llm-semantic

- **`collection delete` command** - Delete all chunks for a specific profile/domain:
  - `llm-semantic collection delete --profile memory` removes all memory embeddings
  - Supports profiles: code, docs, memory, sprints
  - Confirmation prompt (skipped with `--force`)
  - Works with both SQLite and Qdrant storage backends

#### llm-semantic-mcp

- **`llm_semantic_collection_delete` tool** - Delete all chunks for a specific profile from the semantic index:
  - `profile` parameter: code, docs, memory, sprints
  - `force` parameter: skip confirmation

#### llm-support

- **`--checkbox` flag for `format-td-table`** - Add checkbox column to technical debt tables for tracking completion:
  - Adds empty checkboxes `[ ]` to the first column of each table
  - Useful for tracking TD items in markdown documents with checklists

### Changed

#### llm-semantic-mcp

- **Improved documentation** - Default config path explicitly shown in tool descriptions:
  - Changed from "Requires config file with semantic.*_collection defined"
  - To: "Uses default config (.planning/.config/config.yaml) with semantic.*_collection defined"

### Fixed

#### llm-semantic-mcp

- **Memory tools default to SQLite instead of respecting config** - Memory MCP tools now automatically inject the "memory" profile to respect `config.yaml` settings like `semantic.memory_storage: qdrant`:
  - Previously: `memory_store`, `memory_list`, `memory_delete`, `memory_promote`, and `memory_stats` defaulted to SQLite even when config specified Qdrant
  - Now automatically applies `memory` profile defaults, matching the pattern of `search_code`, `search_docs`, and `search_memory` convenience wrappers

## [1.8.1] - 2026-01-23

### Added

#### llm-semantic

- **Search alias commands** - Convenience CLI commands for profile-specific searches:
  - `llm-semantic code-search <query>` - alias for `search --profile code`
  - `llm-semantic docs-search <query>` - alias for `search --profile docs`
  - `llm-semantic memory-search <query>` - alias for `search --profile memory`
  - All flags from `search` command are available

## [1.8.0] - 2026-01-23

### Added

#### llm-semantic

- **Reranking support** - Two-stage retrieval with cross-encoder reranking for improved precision:
  - Automatic reranking when `LLM_SEMANTIC_RERANKER_API_URL` environment variable is set
  - Uses Cohere-compatible `/v1/rerank` API endpoint
  - Over-fetches candidates (default: max(topK*5, 50)) then reranks to final topK
  - CLI flags: `--rerank`, `--rerank-candidates`, `--rerank-threshold`, `--no-rerank`
  - Environment variables: `LLM_SEMANTIC_RERANKER_API_URL`, `LLM_SEMANTIC_RERANKER_MODEL`
  - Recommended model: Qwen/Qwen3-Reranker-0.6B (~1GB VRAM)
  - Graceful fallback: logs warning and uses embedding scores if reranker fails
  - MCP tools updated with rerank parameters

- **Upload progress with ETA** - Real-time progress feedback during embedding and upload phases:
  - Displays batch progress for embedding phase: `Embedding: [X/Y batches] N/M chunks (P%) ETA: Xm Ys`
  - Displays batch progress for uploading phase: `Uploading: [X/Y batches] N/M chunks (P%) ETA: Xm Ys`
  - TTY-aware: single-line updates on terminals, periodic logging in non-TTY environments
  - ETA calculation starts after 2 batches for accurate estimation
  - Progress visible when using `--embed-batch-size` with `--batch-size`

- **Parallel batch uploads** - Speed up indexing with concurrent vector upserts:
  - `--parallel N` flag to enable N concurrent batch uploads during indexing
  - Requires `--batch-size` to be set (parallelism only applies to batched mode)
  - Uses errgroup for fail-fast error handling
  - Example: `llm-semantic index --batch-size 64 --parallel 4` uploads 4 batches concurrently

- **Cross-file embedding batching** - Dramatically reduce embedding API calls:
  - `--embed-batch-size N` flag to batch N chunks per embedding API call across multiple files
  - Without this flag: 100 files = 100 API calls (one per file)
  - With `--embed-batch-size 64`: 100 files × 5 chunks = 500 chunks / 64 = 8 API calls
  - Chunks all files first, then batches embedding requests for maximum throughput
  - Works with `--batch-size` and `--parallel` for storage batching
  - Example: `llm-semantic index --embed-batch-size 64 --batch-size 64 --parallel 4`

- **Enhanced `--exclude` flag** - Now supports file patterns in addition to directories:
  - Exclude specific file patterns: `--exclude "*_test.go"` or `--exclude "*.spec.ts"`
  - Still works for directories: `--exclude vendor`
  - Patterns use glob matching (same as `--include`)

- **`--exclude-tests` convenience flag** - Exclude common test files and directories:
  - Excludes test file patterns: `*_test.go`, `*.test.ts`, `*.spec.js`, `test_*.py`, etc.
  - Excludes test directories: `__tests__`, `test`, `tests`, `testdata`, `fixtures`, etc.
  - Covers Go, TypeScript, JavaScript, Python, Rust, PHP, Ruby conventions

- **Benchmark tests for SearchMemory** - `storage_sqlite_bench_test.go` with large index performance verification
- **HTML chunker fallback tests** - TestFallbackToText with comprehensive edge case coverage
- **Markdown chunker list tests** - TestMarkdownChunker_ListContextTracking with 5 test cases for nested lists

### Fixed

#### llm-semantic

- **`--force` now properly clears Qdrant collections** - Fixed issue where `--force` re-index wasn't properly clearing existing data:
  - Collection is now deleted and recreated with the correct embedding dimension
  - Added wait loop to ensure collection deletion completes before recreation
  - Preserves calibration metadata across the clear operation
  - Fixes dimension mismatch errors when switching embedding models

## [1.6.0] - 2026-01-17

### Added

#### llm-semantic

- **Hybrid search with RRF fusion** - Combine dense vector search with lexical BM25 for better results:
  - `--hybrid` flag enables combined search
  - `--fusion-alpha` controls dense vs lexical weighting (0.0-1.0, default 0.7)
  - `--fusion-k` controls RRF smoothing (default 60)

- **Recency boosting** - Recently modified files rank higher:
  - `--recency-boost` enables the feature
  - `--recency-factor` controls boost strength (default 0.5)
  - `--recency-decay` sets half-life in days (default 7)

- **Multi-profile search** - Search across multiple indexes in one query:
  - `--profiles code,docs` searches both code and documentation
  - Results merged and deduplicated by score

- **`multisearch` command** - Execute 1-10 queries in parallel with intelligent result merging:
  - Multi-match boosting: results matching multiple queries score higher
  - Automatic deduplication
  - Output modes: blended (flat), by_query (grouped), by_collection

- **Config file and profile support** - Project-specific semantic search configuration:
  - `--config .planning/.config/config.yaml` loads project settings
  - `--profile code|docs|memory|sprints` selects index profile
  - Profiles define collection names and storage backends per project

- **Sprints profile** - Index sprint planning documents for semantic search

- **Calibration infrastructure** - Automatic threshold calibration per embedding model:
  - Runs on first index, stores high/medium/low thresholds
  - `--recalibrate` forces recalibration
  - `--skip-calibration` bypasses for faster indexing

- **Memory commands** - Consolidated from llm-clarification:
  - `memory store` - Store Q&A pairs with tags
  - `memory search` - Semantic search through memories
  - `memory list` - List stored memories
  - `memory promote` - Promote to CLAUDE.md
  - `memory delete` - Remove entries

- **Markdown chunker** - Semantic chunking for `.md` files by headers and sections

- **HTML chunker** - Semantic chunking for `.html`/`.htm` files by document structure

- **Rust language support** - Native chunker for `.rs` files with support for:
  - Functions (`fn`, `pub fn`, `async fn`, `unsafe fn`)
  - Structs and enums
  - Traits and impl blocks
  - Modules and type aliases

- **Enhanced search output** - Relevance labels (high/medium/low/marginal) based on calibrated thresholds

- **`LLM_SEMANTIC_MODEL` environment variable** - Set default embedding model

#### llm-support

- **8 deterministic workflow tools** (Sprint 8.14):
  - `tdd-compliance` - Analyze git history for TDD compliance scoring
  - `sprint-status` - Determine sprint completion status from metrics
  - `route-td` - Route technical debt by time estimate thresholds
  - `parse-stream` - Parse pipe-delimited and markdown checklist formats
  - `coverage-report` - Calculate requirement coverage from user stories
  - `alignment-check` - Compare requirements against delivered work
  - `validate-risks` - Cross-reference sprint risks with work items
  - `plan-type` - Extract plan type from metadata files

- **YAML command enhancements** (Sprint 9.0):
  - Array bracket notation support: `items[0].name`, `items[-1]`
  - `--quiet` flag suppresses success messages
  - `--dry-run` previews changes without writing
  - `--create` creates file if missing
  - Better error messages for invalid paths

- **`headers` format for `summarize-dir`** - Extract just markdown headers

#### llm-filesystem-mcp

- **Simplified to 15 batch/specialized tools** - Removed redundant single-file operations (use native Claude tools instead)

### Changed

- **Default embedding model** changed from `mxbai-embed-large` to `nomic-embed-text` (8K context, faster, better for code)

### Fixed

- **llm-semantic-mcp**: Binary path now resolves to absolute path on startup - fixes "Disconnected" status when running from directories without local binary
- **llm-semantic**: `--force` flag now properly clears index before rebuilding
- **llm-semantic**: Suppressed Qdrant API key warning in insecure mode
- **llm-support-mcp**: Default template syntax now correctly uses brackets

## [1.5.0] - 2026-01-08

### Added

#### llm-support

- **`highest --paths` flag** - Search multiple directories to find the global highest version number:
  - Useful when items move between `active/`, `completed/`, `pending/` subdirectories
  - Example: `llm-support highest --paths .planning/plans/active,.planning/plans/completed`
  - Returns the highest across all specified directories with correct `FULL_PATH`

#### pkg/pathvalidation

- **Unresolved template variable detection** - New validation package catches common template interpolation failures before creating directories:
  - Detects `{{VAR}}`, `${{VAR}}`, `${VAR}`, `$VAR`, `[[VAR]]`, and `[VAR]` patterns
  - Single bracket `[VAR]` only triggers for uppercase (avoids false positives on `[0]`, `[optional]`)
  - Clear error message: `path contains unresolved template variable '{{NEXT}}' - check your variable substitution`

#### llm-filesystem

- **Path validation on directory creation** - `create_directory` and `create_directories` now validate paths for unresolved template variables before creating

#### llm-support

- **Path validation on init-temp** - `init-temp --name` now validates for unresolved template variables

## [1.4.0] - 2026-01-06

### Added

#### llm-support

- **`extract-links` command** - Extract and rank links from URLs with intelligent scoring:
  - Links scored by HTML context (h1=100, h2=85, nav=30, footer=10, etc.)
  - Modifier bonuses for bold (+15), emphasis (+10), button roles (+10), title attributes (+5)
  - Tracks parent section headings for context
  - Deduplicates links and resolves relative URLs
  - Returns href, text, context, score, and section for each link

- **URL support for `extract-relevant`** - Now accepts HTTP/HTTPS URLs in addition to file paths:
  - HTML content automatically converted to clean markdown-style text
  - Strips scripts, styles, nav, footer elements
  - Preserves document structure (headings, lists, code blocks)

- **`highest` command documentation** - Updated to show `active/pending/completed` subdirectory structure for plans (matching sprints pattern)

#### llm-support-mcp

- **`file_path` parameter alias** - MCP tools now accept `file_path` as an alias for `path`, improving compatibility with LLMs that assume this parameter name

## [1.3.0] - 2026-01-04

### Added

#### llm-filesystem

- `create_directories` - Batch create multiple directories in a single operation
- **Size limit protection for read operations** - Prevents tool output from exceeding Claude's context limits:
  - Smart JSON size estimation accounts for encoding overhead (escaping `\n`, `\t`, `"`, `\` characters)
  - Hybrid checking: pre-check (raw size) + post-read (estimated JSON size)
  - Default 70,000 character limit with `-1` to disable
  - Works for both `read_file` and `read_multiple_files`

#### llm-support

- `runtime` command - Calculate and format elapsed time between epoch timestamps with configurable format (secs, mins, mins-secs, hms, human, compact) and precision
- `clean-temp` command - Clean up temp directories created by `init-temp` with options for removing specific directories, all directories, or directories older than a duration
- Global `--json`/`--min` output modes added to: `math`, `context`, `yaml`, `count`, `args` commands

#### llm-semantic

- Global `--json`/`--min` output flags for all commands
- Improved error handling

#### llm-clarification

- Global `--json`/`--min` output flags for all commands
- Improved error handling

### Fixed

- **llm-clarification-mcp**: Fixed `--file` flag passing (was positional arg)
- **llm-clarification-mcp**: Fixed `sprint_id` and `context_tags` parameter mapping
- **llm-support-mcp**: Removed `--min` from `detect`/`discover_tests` handlers (not supported)
- **llm-support**: Fixed `omitempty` on documented result fields causing missing output
- **llm-support**: Resolved duplicate JSON tag errors in `prompt` and `runtime` commands
- **llm-support**: Removed `count` from key abbreviations for consistency
- **CI**: Fixed missing assets during release cleanup

### Changed

- Pre-commit hook now auto-formats Go files with `gofmt`

## [1.2.0] - 2026-01-01

### Added

#### New Tool: llm-filesystem (27 commands)
Full-featured filesystem operations as a drop-in replacement for fast-filesystem-mcp:

**Core Operations:**
- `read_file` - Read files with auto-chunking and continuation tokens
- `read_multiple_files` - Read multiple files simultaneously
- `write_file` - Write content to files
- `large_write_file` - Write large files with backup and verification
- `list_directory` - List directory with pagination and sorting
- `get_directory_tree` - Recursive tree with configurable depth
- `get_file_info` - Detailed file metadata
- `create_directory` - Create directories recursively

**Search:**
- `search_files` - Find files by name pattern
- `search_code` - Search file contents with context lines
- `search_and_replace` - Bulk find/replace across files

**Editing:**
- `edit_block` - Precise block replacement
- `edit_blocks` - Multiple block edits in one operation
- `edit_file` - Line-based editing (insert/replace/delete)
- `safe_edit` - Edit with backup and dry-run support
- `extract_lines` - Extract specific line ranges

**File Management:**
- `copy_file` - Copy files/directories
- `move_file` - Move/rename files
- `delete_file` - Delete with confirmation
- `batch_file_operations` - Bulk copy/move/delete
- `sync_directories` - Directory synchronization
- `compress_files` - Create zip/tar archives
- `extract_archive` - Extract archives

**Analysis:**
- `get_disk_usage` - Disk space analysis
- `find_large_files` - Find files by size threshold
- `list_allowed_directories` - Show accessible paths

#### New Tool: llm-semantic (4 commands)
Semantic code search using local embeddings:
- `index` - Build semantic index for codebase
- `search` - Natural language code search
- `update` - Incrementally update index
- `status` - Check index status

#### llm-support Enhancements

**New Commands:**
- `context multiset` - Set multiple context variables atomically
- `context multiget` - Get multiple context variables in one call
- `yaml-get` - Get value from YAML config by dot-notation key
- `yaml-set` - Set value in YAML config
- `yaml-multiget` - Get multiple YAML values
- `yaml-multiset` - Set multiple YAML values atomically
- `plan-type` - Detect plan type from metadata
- `git-changes` - Count and list git working tree changes

**Enhanced Commands:**
- `init-temp` - Now returns REPO_ROOT, TODAY, TIMESTAMP, EPOCH, auto-creates context.env
  - New `--with-git` flag adds BRANCH and COMMIT_SHORT
  - New `--skip-context` flag skips context.env creation
  - Reduces prompt setup from 7 operations to 1

**Output Formatting:**
- All commands now support `--min` flag for token-optimized output
- All commands now support `--json` flag for structured output

#### llm-clarification Enhancements
- SQLite storage backend with YAML backward compatibility
- Renamed MCP tools for consistency with CLI commands

### Changed

#### llm-filesystem Breaking Changes (API Parity with fast-filesystem)
Parameter renames for fast-filesystem compatibility:
- `depth` → `max_depth` (get_directory_tree)
- `limit` → `max_results` (find_large_files)
- `min_size` now accepts string format ("100MB" instead of bytes)

Output key renames:
- `root` → `tree` (get_directory_tree)
- `entries` → `items` (list_directory)
- `files` → `results` (search operations)
- `is_dir` → `type` ("file" or "directory")
- `mod_time` → `modified`

New output fields:
- `size_readable` - Human-readable size ("6.70 KB")
- `created`, `accessed` - Additional timestamps
- `extension`, `mime_type` - File type info
- `is_readable`, `is_writable` - Access checks
- `continuation_token`, `auto_chunked` - Pagination support
- `context_before`, `context_after` - Search context lines
- `permissions` - Numeric file permissions

See `docs/llm-filesystem-migration.md` for upgrade guide.

#### Architecture
- CLI + MCP wrapper pattern: All tools now have separate CLI and MCP binaries
- MCP servers wrap CLI binaries for consistent behavior

### Fixed
- llm-filesystem pagination now respects `page_size` parameter
- llm-filesystem tree recursion properly traverses to `max_depth`
- Context operations use file locking for concurrent safety

## [1.1.0] - 2025-12-27

### Added
- **Parameter alias normalization system** for MCP tools - LLMs can now use alternative parameter names and they'll be automatically normalized to canonical names:
  - `target`, `dir`, `directory`, `input` → `path`
  - `template` → `file`
  - `package` → `manifest`
  - `regex`, `search` → `pattern`
  - `prompt`, `description` → `context`
- Canonical parameters always take precedence over aliases when both are provided

### Changed
- **Aligned MCP schema parameter names with CLI flags** - `llm_support_count` now uses `path` parameter (was `target`) for consistency with other tools

### Fixed
- **`llm_support_count` MCP tool** now correctly passes `--path` flag to CLI (was passing as positional argument, causing "required flag 'path' not set" errors)

## [1.0.1] - 2025-12-27

### Changed
- **Migrated MCP servers to official Go SDK** ([github.com/modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk) v1.2.0)
- Removed custom MCP transport implementation in favor of SDK's `StdioTransport`
- Updated Go version requirement to 1.23.0

### Added
- Full Gemini CLI support (tested and verified working)
- Proper MCP protocol compliance via official SDK

### Fixed
- MCP server compatibility with Gemini CLI (previously only worked with Claude)
- Protocol handshake issues with non-Claude MCP clients
- Capabilities response format (now uses object instead of boolean per MCP spec)
- Instructions field placement in initialize response
- Claude and Gemini CLI compatibility verified working

### Removed
- Python MCP wrappers (Go-only implementation)
- Custom MCP transport code (replaced by official SDK)

## [1.0.0] - 2025-12-24

### Added

#### llm-support (32+ commands)

**File Operations:**
- `listdir` - List directory contents with filtering
- `tree` - Display directory tree structure
- `catfiles` - Concatenate multiple files
- `hash` - Calculate file checksums (SHA256, MD5, SHA1)
- `stats` - Show directory/file statistics

**Search:**
- `grep` - Search file contents with regex
- `multigrep` - Search multiple keywords in parallel (10+ keywords in <500ms)
- `multiexists` - Check if multiple files exist

**Code Analysis:**
- `detect` - Detect project type and stack
- `discover-tests` - Find test frameworks and patterns
- `analyze-deps` - Extract file dependencies from markdown
- `partition-work` - Group tasks by file conflicts using graph coloring

**Data Processing:**
- `json` - Query JSON with JSONPath
- `toml` - Query TOML files
- `markdown` - Parse and query markdown
- `extract` - Extract URLs, emails, IPs, variables, todos
- `transform` - Text transformations (case, trim, slug, etc.)
- `count` - Count lines, words, checkboxes
- `encode` - Base64/URL encoding/decoding
- `math` - Evaluate mathematical expressions

**LLM Integration:**
- `prompt` - Execute LLM prompts with templates, caching, retries
- `foreach` - Batch process files with LLM
- `extract-relevant` - Extract relevant content with LLM assistance
- `summarize-dir` - Generate directory summaries with LLM

**Development:**
- `validate` - Validate JSON/YAML/TOML files
- `validate-plan` - Validate sprint plan structure
- `template` - Process Go text templates
- `diff` - Compare files with unified diff
- `report` - Generate reports from data
- `init-temp` - Initialize temporary workspace
- `deps` - Show project dependencies
- `git-context` - Get git context information

#### llm-clarification (12 commands)
- `init` - Initialize clarification tracking file
- `add` - Add new clarification entry
- `list` - List all clarification entries
- `validate` - Validate clarification file format
- `conflicts` - Detect conflicting clarifications
- `normalize` - Normalize clarification entries
- `consolidate` - Merge duplicate entries
- `candidates` - Find candidate clarifications
- `cluster` - Group related clarifications
- `match` - Match clarifications to context
- `promote` - Promote clarification to specification

#### Infrastructure
- GitHub Actions CI/CD pipeline
- Cross-platform builds (Linux, macOS, Windows; amd64, arm64)
- SHA256 checksums for releases
- Comprehensive test suite (76%+ coverage)
- Benchmark tests for performance verification
- Golden file testing infrastructure

### Performance

Measured on llm-interface (21,322 files, 459MB):

| Operation | What it did | Time |
|-----------|-------------|------|
| Startup | `--help` | 6ms |
| MCP Server | Initialize handshake | 4ms |
| detect | Identify project stack | 6ms |
| tree | 3 levels, 847 entries | 22ms |
| listdir | src/ directory (45 items) | 42ms |
| grep | "function" in 21k files (58,296 matches) | 581ms |
| multigrep | 5 keywords in 21k files (156,893 matches) | 1.47s |
| hash | SHA256 of package.json | 6ms |
| count | Lines in package.json | 6ms |

Binary size: 14-15MB per platform.

### Technical Details

- Written in Go 1.22+
- Uses Cobra CLI framework
- Integrates with ripgrep for fast search
- OpenAI-compatible LLM API with retry and caching
- Race-condition free (verified with `go test -race`)

[Unreleased]: https://github.com/samestrin/llm-tools/compare/v1.7.0...HEAD
[1.7.0]: https://github.com/samestrin/llm-tools/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/samestrin/llm-tools/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/samestrin/llm-tools/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/samestrin/llm-tools/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/samestrin/llm-tools/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/samestrin/llm-tools/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/samestrin/llm-tools/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/samestrin/llm-tools/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/samestrin/llm-tools/releases/tag/v1.0.0

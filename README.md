# eucli-run

`eucli-run` is a standalone, single-binary Rust CLI for **repository-agnostic, location-agnostic repository registration and command dispatch**.

Repositories only keep a declarative JSON action dictionary — no per-repo runtime scripts. Register a repository once, then execute its actions from any working directory.

## Installation

```sh
cargo install --path .
```

The installed binary is `eucli-run` (`eucli-run.exe` on Windows).

## Configuration

`eucli-run` is fully portable: its configuration lives next to the executable. The registry file is resolved as:

1. Global flag `--registry <PATH>`, when passed.
2. Otherwise `registry.json` in the directory containing the running executable.

No OS config directory (`%APPDATA%`, `~/.config`, …) and no environment variable is consulted. Copying the binary to another directory creates an independent instance with its own registry.

```powershell
# Example: portable instance whose registry sits beside the binary
Copy-Item .\eucli-run.exe E:\tools\eucli-run\
E:\tools\eucli-run\eucli-run.exe list   # reads E:\tools\eucli-run\registry.json
```

### Registry format (`registry.json`, v1)

```json
{
  "version": 1,
  "repos": {
    "ai-draw": {
      "path": "E:\\eucli-project\\ai-draw",
      "manifest": null
    }
  }
}
```

Repository ids are limited to ASCII letters, digits, `.`, `_`, and `-`.

## Manifest discovery & schema

For a registered repository root `<repo_root>`, the action manifest is discovered in this order:

1. The explicit `--manifest` override recorded at registration (resolved relative to `<repo_root>` when not absolute)
2. `<repo_root>/eucli-run.json`
3. `<repo_root>/.eucli-run/actions.json`

The parent directory of the discovered manifest is the base for relative `cwd` values. An explicit `--manifest` may point anywhere under the repository root, so any custom layout (for example `custom/actions.json`) is supported.

```json
{
  "$comment": "unknown keys are ignored",
  "runner": "ignored legacy field",
  "cwd": ".",
  "actions": {
    "helloworld": "echo helloworld",
    "package": {
      "command": "node ../scripts/package-app.mjs",
      "cwd": ".",
      "env": { "NODE_ENV": "production" },
      "artifact": {
        "path": "zipPath",
        "name": "manifest.archive.name",
        "sha256": "sha256"
      }
    }
  }
}
```

- `actions` entries are either a command string or an object with `command`, `cwd`, `env`, and `artifact`.
- `artifact` maps receipt field names to **dotted paths** inside the JSON printed by the command's stdout; only string leaves are recorded.
- Unknown top-level keys (such as `$comment`, `customMeta`) and unknown action keys are ignored, so manifests may carry extension fields freely.

## Commands

| Command | Description |
| --- | --- |
| `eucli-run register <ID> <PATH> [--manifest <PATH>]` | Validate the id, absolute path, and manifest (including every action), then add or update the repository. Prints `Registered <id> -> <path>` or `Updated <id>: <old> -> <new>`. |
| `eucli-run unregister <ID>` | Remove a repository from the registry. |
| `eucli-run list [--json]` | Inspect every repository in sorted order. Text mode prints the registry path, the count, and `[OK]  <id>  <path> (<n> actions)` / `[ERR] <id>  <error>` lines. Exits `1` when any repository is broken. |
| `eucli-run path <ID>` | Print only the absolute repository path. |
| `eucli-run actions <ID> [--json]` | List sorted action names with their commands. |
| `eucli-run run <ID> <ACTION> [--receipt] [--receipt-prefix <PREFIX>] [--json] [-- <EXTRA_ARGS>...]` | Execute an action. Extra arguments after `--` are appended to the command. |

### Run output modes

| Flags | stdout | stderr |
| --- | --- | --- |
| *(none)* | action stdout, streamed live | action stderr, streamed live |
| `--receipt` | action stdout, then `<PREFIX><receipt json>\n` | action stderr, streamed live |
| `--json` | only `<compact receipt json>\n` (raw stdout suppressed) | action stderr, streamed live |

Pre-execution failures (unregistered repository, missing manifest, undefined action) still emit a failure receipt in `--receipt` / `--json` mode and exit `1`.

Exit codes: `0` on success; the child command's non-zero exit code when it failed; `1` for pre-execution errors or non-zero codes reported as `0`.

## Receipt contract (version 1)

```json
{
  "contractVersion": 1,
  "repo": "ai-draw",
  "action": "package",
  "status": "succeeded",
  "exitCode": 0,
  "error": "",
  "data": {
    "result": { "zipPath": "out/app.zip" },
    "artifact": { "path": "out/app.zip" }
  }
}
```

- `status` is `"succeeded"` when the command exited `0`, otherwise `"failed"`.
- `exitCode` is `null` when the action never spawned (pre-execution failure).
- `error` carries `eucli-run`'s own error message; it is `""` when the command ran (even if it exited non-zero).
- `data.result` is the command's trimmed stdout parsed as JSON, or `null` when it is not valid JSON.
- `data.artifact` contains the string values projected through the action's `artifact` map.
- Receipt lines use the prefix `EUCLI-RUN-RECEIPT: ` by default and always start on a fresh line.

## Development

```sh
# Unified fast local verification (Rust fmt/clippy/test + .dev-tools static/meta/unit checks)
go -C .dev-tools run ./cmd/run-actions --root .. verify-fast

# Full offline local verification (includes isolation, testdata, repro-build, benchmark, placeholders)
go -C .dev-tools run ./cmd/run-actions --root .. verify-all-local

# Sync local 100-run rolling archive of cloud CI & release logs
go -C .dev-tools run ./cmd/ci-logs --root ..

# Direct Cargo commands
cargo test
cargo clippy --all-targets -- -D warnings
cargo build --release
```

## Verification & Governance Tools Index

All test and governance tooling lives in the isolated pure-Go `.dev-tools/` module (aligned with `eucli-repo-base` and `eucli-test-base` per [`eucli-templates.json`](eucli-templates.json); see [`.dev-tools/README.md`](.dev-tools/README.md)):

### Base Support & Orchestration

| Module / Tool | Purpose | When to read |
| --- | --- | --- |
| [Dev-Tools Overview (`.dev-tools/`)](.dev-tools/README.md) | Index and architecture of the isolated zero-dependency Go governance module | Navigating repo-level verification and governance tooling |
| [Shared Support (`common/`)](.dev-tools/common/README.md) | Zero-dependency primitives: isolated sessions, process-tree cleanup, testdata engine, action runner, CI router, rolling CI log archiver | Extending verification atoms or writing isolated runtime checks |
| [Action Orchestrator (`run-actions`)](.dev-tools/cmd/run-actions/README.md) | Reads `eucli-run.json` and runs layered verification wrappers sequentially or with bounded parallelism across platforms | Maintaining or troubleshooting layered actions |
| [Cloud CI Router (`ci-route`)](.dev-tools/cmd/ci-route/README.md) | Routes heavy checks (`verify-all` / `verify-instances`) to GitHub Actions (auto-archiving logs on completion) with `*-local` fallback | Adjusting cloud verification routing or offline fallback |
| [Cloud CI Rolling Log Archive (`ci-logs`)](.dev-tools/cmd/ci-logs/README.md) | Incrementally syncs the latest 100 cloud CI & release runs (logs, job timings, index) to local rolling archive (`runtime/ci-logs/` or `.ci-logs/`) | Reviewing CI latency bottlenecks, flakiness, and failure history |
| [Test Data Generator (`eucli-testdata`)](.dev-tools/cmd/eucli-testdata/README.md) | Recommended for daily dev & debugging: deterministic test-data-as-code CLI with external directory injection and safe cleanup | Generating or extending deterministic isolated test fixtures |

### Independent Verification Atoms

| Atom | Purpose | Coverage |
| --- | --- | --- |
| [Doc Check (`verify-doc-check`)](.dev-tools/cmd/verify-doc-check/README.md) | Runs strict one-hop `edm` document validation | Dead links, orphan docs, hop depth, git anchors & negative proofs |
| [Secret Scan (`verify-secret-scan`)](.dev-tools/cmd/verify-secret-scan/README.md) | Runs redacted `gitleaks` scans across dir/staged/git history | `.gitleaks.toml` default-rule inheritance & synthetic trap negative proof |
| [Static Lint (`verify-static-lint`)](.dev-tools/cmd/verify-static-lint/README.md) | Runs `gofmt`, `go build`, `go vet`, and `golangci-lint` v2 | `.dev-tools` Go compilation, typing & strict lint rules |
| [SSOT Baseline (`verify-ssot`)](.dev-tools/cmd/verify-ssot/README.md) | Cross-manifest version SSOT baseline + repo customization checklist | Detects version drift across manifests & guides domain SSOT checks |
| [Multi-Stack Lint Baseline (`verify-lint-baseline`)](.dev-tools/cmd/verify-lint-baseline/README.md) | Recursive Rust/TS/Python strict lint baseline (`LINT-09/10/11`) | Verifies `Cargo.toml` `[lints.clippy]` baseline & guides stack expansion |
| [Timeout Anti-Pattern Baseline (`verify-timeout-baseline`)](.dev-tools/cmd/verify-timeout-baseline/README.md) | Scans non-test Go/JS/TS code for hardcoded timeouts (`AP-01`) | Blocks literal hardcoded timeouts & guides activity-based timeout checks |
| [Test System Meta-Audit (`verify-test-system`)](.dev-tools/cmd/verify-test-system/README.md) | Meta-audits the repository's own verification & governance compliance | Import isolation, `SIZE-01`, `CI-01/02`, `DOC-*`, `SEC-*`, `TPL-01`, `ACT-01` |
| [Isolation Self-Check (`verify-isolation`)](.dev-tools/cmd/verify-isolation/README.md) | End-to-end probe verifying multi-instance isolation & zero pollution | Port/data isolation, lock/port conflict rejection, process-tree cleanup |
| [Testdata Baseline & E2E (`verify-testdata`)](.dev-tools/cmd/verify-testdata/README.md) | Baseline + template notice: verifies `eucli-testdata` catalog (`--static` in `verify-static`) and full determinism/path-guard/cleanup E2E lifecycle | Read-only catalog check + daily dev reminder in `verify-static`, full black-box sandbox check in `verify-instances-local` |
| [Reproducible Build (`verify-repro-build`)](.dev-tools/cmd/verify-repro-build/README.md) | Double-builds in isolated dirs/caches and compares SHA-256 digests | Byte-identical build verification & workspace zero pollution |
| [Benchmark Gate (`verify-benchmark`)](.dev-tools/cmd/verify-benchmark/README.md) | Warmup + multi-round median/P95 performance benchmark atom | Absolute thresholds & baseline regression detection |

### Repo-Tailored Placeholders (Rust CLI Scope)

| Placeholder | Scenario | Status |
| --- | --- | --- |
| [Functional Correctness (`verify-functional`)](.dev-tools/cmd/verify-functional/README.md) | CLI/manifest/receipt contract regressions & property/fuzz tests | Placeholder (extend or drop once finalized) |
| [Data Migration (`verify-data-migration`)](.dev-tools/cmd/verify-data-migration/README.md) | `registry.json` schema evolution, compatibility & corruption recovery | Placeholder (extend or drop once finalized) |
| [Subprocess Safety (`verify-subprocess-safety`)](.dev-tools/cmd/verify-subprocess-safety/README.md) | Child command output throttling & full process-tree cleanup | Placeholder (extend or drop once finalized) |
| [Security Policy (`verify-security-policy`)](.dev-tools/cmd/verify-security-policy/README.md) | Repo id, env key, path normalization & manifest boundary validation | Placeholder (extend or drop once finalized) |
| [Build Cache (`verify-build-cache`)](.dev-tools/cmd/verify-build-cache/README.md) | Shared Rust Cargo cache consistency between CI and Release workflows | Placeholder (extend or drop once finalized) |
| [Path Centralization (`verify-path-centralization`)](.dev-tools/cmd/verify-path-centralization/README.md) | Centralizing `registry.json`, candidate manifests & temp script paths | Placeholder (extend or drop once finalized) |

## Release

- **Default (Cloud Release)**: Manually dispatch [`.github/workflows/release.yml`](.github/workflows/release.yml) (e.g. `gh workflow run release.yml -f dry_run=true` for a dry run, or `gh workflow run release.yml` for a full release). It calls Layer-2 domain workflow `eucli-projects/eucli-cli-release-workflows/.github/workflows/release-cli.yml@main` (which dynamically stitches Layer-1 pure core `eucli-projects/release-workflows` at runtime), publishes the built artifacts to this repository's GitHub Releases, and atomically updates `catalog.json` in `eucli-projects/eucli-cli-release` (public org repositories automatically inherit `INDEX_REPO_TOKEN`).
- **Optional (Local Release)**: Only when local execution is explicitly requested, use the same zero-dependency Layer-2 domain engine `eucli-projects/eucli-cli-release-workflows` (`node <eucli-cli-release-workflows>/bin/cli-release.mjs --core <release-workflows> --repo . ...`, stitching Layer-1 pure core `eucli-projects/release-workflows` at runtime). Do not use retired legacy external release CLIs.

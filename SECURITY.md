<!-- BEGIN MICROSOFT SECURITY.MD V1.0.0 BLOCK -->

## Security

Microsoft takes the security of our software products and services seriously, which
includes all source code repositories in our GitHub organizations.

**Please do not report security vulnerabilities through public GitHub issues.**

For security reporting information, locations, contact information, and policies,
please review the latest guidance for Microsoft repositories at
[https://aka.ms/SECURITY.md](https://aka.ms/SECURITY.md).

<!-- END MICROSOFT SECURITY.MD BLOCK -->

## Remediation campaign: 2026-12-08

Tracking: [issue #3](https://github.com/DarbotLM/agent-studio-bench/issues/3)
and [draft PR #4](https://github.com/DarbotLM/agent-studio-bench/pull/4).
This is a remediation checkpoint, not a declaration that the issue can be closed.

### Inventory and ownership

| Inventory | Observed result |
| --- | --- |
| [Dependabot alerts](https://github.com/DarbotLM/agent-studio-bench/security/dependabot) | API access blocked by the runner proxy; the issue's 365-alert snapshot is **not reverified**. |
| [Code-scanning alerts](https://github.com/DarbotLM/agent-studio-bench/security/code-scanning) | API returned 403, resource not accessible by integration; current count unknown. |
| [Secret-scanning alerts](https://github.com/DarbotLM/agent-studio-bench/security/secret-scanning) | API returned 403; repository and organization-wide counts cannot be verified here. |
| [Open PRs](https://github.com/DarbotLM/agent-studio-bench/pulls) | One: this draft campaign PR; zero Dependabot PRs and zero other PRs. No review threads at inventory time. |
| Python dependency audit | 305 advisory records in 22 packages before remediation; zero after, including optional ML dependencies and both platform-specific AnyIO versions. These are local audit records, not GitHub alert counts. |
| Documentation npm audit | 23 audit vulnerability entries, including propagated dependency findings (17 high, 5 moderate, 1 low), before; zero after. |
| Visualizer npm audit | 19 audit vulnerability entries, including propagated dependency findings (1 critical, 11 high, 6 moderate, 1 low), before; zero after. |

The [advisory inventory](docs/security-inventory.json) contains 307 direct links
covering the locally identified findings, including records without GHSA aliases.
Its npm entries consolidate underlying advisories rather than repeating every
propagated dependency finding. GitHub alert-number links cannot be enumerated without security-alert
read access. Owner for the outstanding access, review, and workflow-approval
decisions: repository maintainer @dayour. No findings were dismissed, no risk was
accepted on the maintainer's behalf, and no PR was merged or protections bypassed.
An authorized maintainer must refresh the GitHub inventories after merge, attach
the resulting alert/commit links to issue #3, and decide whether it can be closed.
Posting this checkpoint with `gh issue comment 3` also returned HTTP 403 from
`https://api.github.com/graphql`; the issue was not updated by this session.

### Triage and remediation

- **First priority: code execution, authentication, and untrusted input.** Upgrade
  PyTorch, Transformers, sentence-transformers, Pillow, PyJWT, cryptography, and
  the HTTP/authentication dependency chains. Model/checkpoint loading is optional
  (`rnr`) but executable when enabled; do not treat optional dependencies as
  unreachable or load untrusted models. Pillow processes image inputs, while the
  HTTP dependencies are used by the API and provider clients.
- **Critical npm finding:** cross-spawn command injection affects Windows build/
  lint tooling, rather than a served browser API. Patch it even though exploitability
  depends on attacker-controlled commands/arguments on Windows.
- **High/moderate npm findings:** patch documentation renderers/sanitizers and
  build dependencies. Mermaid/Vue/KaTeX affect rendered documentation; Vite's
  file-disclosure/development-server findings require a running development server.
  Do not expose development servers to untrusted networks.
- npm severities above come from `npm audit`; `pip-audit` does not supply CVSS
  severity in its JSON output. Python priority is based on impact and reachable
  functionality, not an invented per-alert severity or an assertion of exploitation.
- Retain stable VitePress 1.x and its Mermaid plugin. Override Vite to the patched,
  plugin-compatible 6.x line and KaTeX to 0.19.x because their upstream ranges
  otherwise retain vulnerable versions. The documentation production build passes;
  revisit these overrides when stable upstream ranges incorporate the fixes.
- Use the root workspace `uv.lock` for Python, including when working inside the
  marketplace package. Remove the obsolete nested marketplace lock and orphaned
  visualizer Python lock (the visualizer is an npm project).
- CI selects Python 3.14 via `UV_PYTHON`, pins uv 0.13.13, and installs with
  `uv sync --locked`. Previously,
  [tests](https://github.com/DarbotLM/agent-studio-bench/actions/runs/44068042147),
  [Ruff](https://github.com/DarbotLM/agent-studio-bench/actions/runs/44068042214), and
  [Pyright](https://github.com/DarbotLM/agent-studio-bench/actions/runs/44068044564)
  failed before validation because the old PyTorch/Pydantic-core wheels did not
  support Python 3.14. Patched dependencies install on that interpreter without
  suppressing compatibility checks.
- Dependabot now covers the uv workspace, both npm projects, and GitHub Actions.

### Validation checkpoint

Executed from the repository root with uv 0.13.13, Python 3.14.10, Node 24.22.1,
npm 11.19.1, and pip-audit 2.10.1:

| Command/check | Result |
| --- | --- |
| `uv lock --check` | Pass |
| `uv sync --locked` and `uv sync --locked --all-extras` | Pass, including real optional ML imports |
| `uv run --locked pytest -m "not skip_ci and not rnr and not postgres" packages/magentic-marketplace/tests/` | 201 passed, 64 skipped, 68 deselected; 5 upstream deprecation warnings |
| Targeted platform/protocol tests with the same markers | 174 passed, 64 skipped, 34 deselected |
| `uv run --locked --all-extras poe type` | 0 errors, 0 warnings |
| `uv run --locked --all-extras poe spell` | Pass |
| `uv run --locked poe format` | Fails: 9 existing, untouched Python files need formatting |
| `uv run --locked poe lint` | Fails: 168 existing errors in untouched Python files |
| `uv run --locked --all-extras magentic-marketplace --help` | Pass |
| `npm --prefix docs ci` and `npm --prefix docs run docs:build` | Pass; bundle-size warning only |
| `npm --prefix packages/marketplace-visualizer ci`, `run build`, and `run check` | Pass |
| `npm audit` in each npm project | Zero findings |
| `pip-audit --no-deps --disable-pip` over every registry package/version in `uv.lock` | Zero findings; audit duplicate-name platform versions in separate requirement inputs |
| Real PyTorch, Transformers, sentence-transformers imports | Pass: 2.15.0, 5.27.0, 6.3.0 |
| `uv run --locked --all-extras pytest -m "rnr and not postgres and not skip_ci" packages/magentic-marketplace/tests/protocol/test_search.py` | Interrupted while the first of 3 selected tests waited for model downloads; not a pass |
| Bounded `RetrieveAndRerank()` initialization | Timed out at 60 seconds (exit 124); repeated DNS errors for `huggingface.co`, also reproduced by curl (exit 6) |
| Local docs development server and KaTeX formula rendering | Pass |
| Existing `scripts/check_emoji.sh` against the base commit | Pass |
| Secret scanning of all added/modified files | No secrets detected |
| CodeQL analysis of changed Actions configuration | Zero alerts; not a replacement for the inaccessible repository alert inventory |

Do not confuse local checks with approved GitHub required checks. The current PR
workflows returned `action_required` with no jobs; an authorized maintainer must
approve them. Runs for remediation commit
[`12742be`](https://github.com/DarbotLM/agent-studio-bench/commit/12742be901a659f80b8e676f943af039e1ef8eb5):
[tests](https://github.com/DarbotLM/agent-studio-bench/actions/runs/48189682302),
[Ruff](https://github.com/DarbotLM/agent-studio-bench/actions/runs/48189682105),
[Pyright](https://github.com/DarbotLM/agent-studio-bench/actions/runs/48189682119),
[emoji](https://github.com/DarbotLM/agent-studio-bench/actions/runs/48189682115), and
[PR size](https://github.com/DarbotLM/agent-studio-bench/actions/runs/48189682235).
Ruff baseline failures remain blockers, not exclusions or accepted
risk. Credentialed provider and PostgreSQL tests are not claimed as executed.
Owner @dayour must also arrange network-enabled RNR validation with the real
models before accepting the optional ML upgrades; no substitute model was used.
The existing PR-size check also enforces a hard 300-line limit, including
lockfiles; this campaign exceeds it. Owner @dayour must arrange smaller,
independently validated follow-up PRs before merging rather than raising the
limit or excluding dependency changes from the check.
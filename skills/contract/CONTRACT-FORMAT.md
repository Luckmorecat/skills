# Work contract

Use one contract layout for small and large work. Keep it self-contained, let coverage determine its length, and omit conditional sections that do not apply.

Separate **Contract** (normative requirements and settled decisions binding on implementation and review) from **Session handoff** (point-in-time navigational context verified as of the inspected revision).

```markdown
# <Title>

- **Status**: approved | draft
- **Readiness**: ready | blocked (B1, ...)
- **Repository**: <abs root> (<remote>) | none
- **Branch / Revision**: <branch or worktree> @ <SHA | unborn>
- **Updated**: <YYYY-MM-DD>

## Contract
*Normative: binding requirements, decisions, and boundaries.*
...

## Session handoff
*Navigational as of `<SHA | unborn>`: recheck paths and commands if `HEAD` moved.*
...
```

Omit **Branch / Revision** when **Repository** is `none`, and omit **Session handoff** when no repository or external session artifacts apply. Preserve existing authorization in **Status** without requiring another approval round; distinguish a `draft` from an `approved` contract.

## Contract sections (normative)

- **Goal** — what changes and why, in a few lines. Add distinct user or caller perspectives only when multiple actors or non-obvious motivation require them.
- **Scope and exclusions** — what is in scope, what stays explicitly out of scope, and hard constraints (compatibility, security, performance, platform, external limits).
- **Acceptance** — observable success, failure, and boundary examples with stable IDs (`AC-1`, `AC-2`, ...), covering every agreed behavior.
- **Settled decisions** — every settled behavioral and technical choice with its rationale and status (`approved` or `delegated`), preserving existing identifiers. Cover component responsibilities, interfaces and API contracts, data or schema changes, interactions and state transitions, failure behavior, and compatibility where relevant. Include a **Ruled out** sub-list naming alternatives considered and discarded with the reason, so a fresh session does not reopen them. Add a minimal schema, type shape, or state model only when it expresses a settled choice more precisely than prose. Leave undecided routine implementation details open.
- **Delegated discretion and precedence** *(conditional — omit when no delegated choices or precedence rules apply)* — choices explicitly delegated to the next session with their bounds, plus tie-breaking precedence rules (for example: current system behavior holds where unspecified; unshown cases follow existing project patterns; approved evidence outranks implementation where they disagree).
- **Sources of truth** *(conditional — include only when specs, designs, UX audits, or prototypes settle behavior beyond `Acceptance`)* — list each source with its kind, what it settles and leaves open, its precedence relative to this contract and current behavior, and its **pinned** version, commit SHA, path, or snapshot. Flag any unpinned mutable source as a blocking item in `Open choices`.
  - **Prototype reference** *(include under Sources of truth when a chosen prototype settles UI or logic)* — record the pinned reference (branch, commit SHA, path, and variant key) and kind (`ui`, `logic`, or both) with its committed code and evidence (screenshots, scenarios, or traces), the winning variant and any borrowed parts, what it settles and leaves open, the supplied reconciliation mapping, and precedence rules. The pinned reference is approved behavior. Keep a ledger of resolved gaps with `D<n>` IDs: what came up, decision, reason, and status (`settled` or `overturned`, naming its replacement).
- **Verification** — observable proof mapped to every `AC-*` ID. Name the behavior to exercise, test boundary, relevant existing tests to follow, new coverage to create, and required integration, API, or UI checks. Prefer existing boundaries that prove behavior reliably; exercise implementation details through their observable effects. With a prototype reference, name the reference states, viewports, or scenarios to compare against. For larger scope awaiting slicing, state the verification approach without inventing premature implementation details.
- **Open choices and unverified claims** *(conditional — omit when none)* — keep unresolved proposals and unverified assumptions separate from settled decisions, split into:
  - **Blocking** (`B1`, `B2`, ...): unresolved choices, unpinned sources, or code contradictions that prevent dependent work from proceeding, naming affected `AC-*` IDs and what resolves each (or a bounded investigation with one question, effort limit, and observable result).
  - **Non-blocking**: deferred questions or low-risk assumptions that do not block execution, with their impact.

## Session handoff sections (navigational)

- **Starting points** *(conditional — omit when no repository exists)* — relevant file paths, key symbols, existing test files, and exact verification commands with their source (for example `package.json`, `Makefile`, or CI config). Tag every entry `verified` (inspected or checked in session), `unverified`, or `to create`. Keep entries as concise pointers rather than copied source listings.
- **Codebase facts and gotchas** *(conditional — omit when none)* — non-obvious current behavior, constraints, dead ends already checked, and applicable repository rule files beyond `AGENTS.md`, `CLAUDE.md`, or `.github/copilot-instructions.md`. Keep current facts visibly distinct from proposed changes.
- **Workspace state** *(conditional — omit when the tree is clean and no external artifacts exist)* — pre-existing dirty paths in the repository (so the next session leaves them untouched), worktree/branch notes, and absolute paths to session artifacts outside the repository (such as screenshots, traces, or reference exports).

## Storage

Save a new `contract.md` outside the repository so it cannot leak into commits or dirty snapshots:

```bash
striker_root="${STRIKER_ROOT:-${XDG_STATE_HOME:-$HOME/.local/state}/striker}"
if repo_root=$(git rev-parse --show-toplevel 2>/dev/null); then
  repo=$(basename "$repo_root")
else
  repo=$(basename "$PWD")
fi
slug="oauth-device-flow"   # replace with a short kebab-case summary
mkdir -p "$striker_root/contracts/$repo"
mkdir "$striker_root/contracts/$repo/$slug-$(date +%F)"
```

Create the leaf without `-p`; if it exists, choose a more specific slug. Write `contract.md` inside that directory (co-locate any saved snapshots or evidence files there when needed) and return its absolute path.

## Amending an existing contract

When amending a supplied contract, update it in place:

- Preserve existing `AC-*`, `D<n>`, and `B<n>` identifiers; mark superseded items rather than renumbering them.
- Refresh **Updated**, **Readiness**, **Branch / Revision** (if re-inspected), and any starting points invalidated by the change.
- Append an entry under an `## Amendments` section recording the date, previous decision or behavior, replacement, reason, approval or unresolved-proposal status, and affected `AC-*` IDs.

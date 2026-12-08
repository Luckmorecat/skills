---
name: contract
description: Synthesize settled conversation or supplied documents into a self-contained work contract for a fresh execution or planning session.
disable-model-invocation: true
---

Create or amend a self-contained work contract that lets a fresh session execute or plan the work without this conversation. Synthesize directly from what is already settled, keeping the repository read-only and writing only the contract file outside it.

## 1. Harvest and reconcile

Gather every agreed need, scope boundary, exclusion, decision, delegated choice, precedence rule, and source of truth from the full conversation and any supplied documents. Reconcile earlier exploration against later turns so only final settled intent enters the contract, recording discarded alternatives and their reasons as ruled-out choices so a fresh session does not relitigate them.

Preserve existing identifiers (`AC-*`, `D<n>`, `B<n>`), approval status, and delegation bounds. Keep unverified claims, proposals, and open questions strictly separate from settled decisions.

## 2. Verify handoff gaps

Reuse files, symbols, test boundaries, gotchas, and check commands already verified during this session. When working in a repository, inspect only the missing essentials a fresh session needs to start cleanly: git context (root, remote, branch/worktree, `HEAD` or `unborn`, dirty paths), key entry paths and symbols, relevant existing test seams, and runnable verification commands with their source (such as `package.json` or `Makefile`).

Do targeted checks inline. Dispatch a bounded read-only subagent only when locating starting points or test boundaries requires broad multi-file inspection that would bloat this session. Keep verified codebase facts separate from proposed changes, and tag each starting point and command as `verified`, `unverified`, or `to create`.

Record any newly uncovered code contradiction or unresolved choice affecting behavior, scope, interfaces, persistent data, security, or dependencies as a blocking open choice instead of opening a new discovery round.

## 3. Write or amend the contract

Read and follow [CONTRACT-FORMAT.md](CONTRACT-FORMAT.md) for layout, storage, and amendment rules. Scale detail to the work and omit empty conditional sections.

The contract is complete when:

- every settled behavior has a stable acceptance ID (`AC-*`) linked to observable verification;
- normative contract intent is clearly separated from point-in-time session handoff context anchored to the inspected revision;
- every external or prototype source of truth names what it settles, its precedence, and a pinned version, commit, or snapshot, or is flagged blocking;
- every listed starting point and verification command carries its status (`verified`, `unverified`, or `to create`);
- blocking gaps and code contradictions are separated from non-blocking items, naming affected acceptance IDs and what resolves each.

## 4. Return handoff

Return in chat, then stop so the user chooses what happens next:

- the absolute path to `contract.md`;
- readiness (`ready` or `blocked`) and approval state (`approved` or `draft`);
- any blocking open choices, unpinned sources, or code contradictions.

---
name: upgrade-dependencies
description: "Plan, apply, and verify dependency upgrades across a project's manifests and lockfiles, one verifiable unit at a time. Use when the user asks to upgrade, update, or bump dependencies, check outdated packages, or audit dependency versions."
disable-model-invocation: true
---

# Upgrade dependencies

Take a project's dependencies from their current state to a verified upgraded state. A dependency bump is a behavior change: lockfile resolution is not proof, and a green import is not proof the upgrade worked in the product.

Companion skills: `principle-sequence-verifiable-units` for unit size and order, `principle-prove-it-works` for verification, `blast-radius` when the upgrade touches public behavior, `diagnosing-bugs` when a failure is unclear.

## 1. Ground

- Read repo guidance (`AGENTS.md`, `CLAUDE.md`, README, CI config, any verification skill) and identify every package manager in use.
- Find every manifest and lockfile, not just the root: subprojects, tool dirs, examples, test suites. Note which are runtime, dev, test, optional, or generated.
- Read constraints before touching them: exact pins (`==`, `=`), floors (`>=`), upper bounds, extras, locks, and inline comments. They encode compatibility and security decisions. Keep the project's pin style, and keep comments factual.
- Check `git status`; leave unrelated edits untouched. If the tree is dirty, use a disposable worktree or isolate changes rather than folding in-progress work into upgrade commits.
- Run the repo's existing checks before changing anything and record the baseline command/result. A red baseline stays red unless fixing it is part of the request.
- Record pre-existing environment noise so later breakage is distinguishable: `pip check` conflicts, orphan packages installed but required by nothing, and per-manifest index lanes (`--extra-index-url`, `--index-url`) that steer where binary wheels resolve from.

If the user only asked what is outdated or wants an audit, stop after step 2 with the inventory and plan; make no edits.

## 2. Inventory available upgrades

Use the ecosystem's own tooling: package-manager outdated/audit commands and registry metadata. Never guess versions.

- List outdated packages per manifest: current → wanted → latest. Separate direct from transitive and patch/minor from major (including 0.x minor).
- Check advisories where tooling exists (`pip-audit`, `npm audit`/`pnpm audit`, `cargo audit`, ...). Track security fixes separately.
- For an advisory with no released fix, check whether the package is imported at all: removing a dead dependency closes the advisory, and orphan packages (required by nothing, absent from manifests) can go with it.
- For each candidate, record every manifest that pins it, its current constraint, the latest version inside the declared range, the latest outside it, and whether the pin is intentional.
- If a dependency appears in several manifests, update all copies together or confirm why one must lag. Drift between copies can make install order downgrade a package (one file pins newer than another).
- Read changelog and migration notes for every major and 0.x minor bump, and anything with breaking-change signals. Note API removals, runtime floor changes, and required transitive moves before deciding.
- For every major bump, verify provenance when the latest version's project origin differs from the installed one's (fork, rename, community continuation vs takeover).
- With no lockfile, open floors are resolution policy: report which majors arrive ambiently on the next refresh — not pinning is itself a decision.

Tooling hints, not a substitute for the project's manager: Python `pip list --outdated`/`uv pip list --outdated`/`poetry show --outdated` plus `uv lock`/`pip-compile`; Node `npm outdated`/`pnpm outdated`/`yarn outdated`/`bun outdated` plus `audit` and the matching install/update command; Rust `cargo update --dry-run`/`cargo audit`; Go `go list -u -m all`/`go mod tidy`.

## 3. Split into verifiable units

- One unit is one package family (packages that must move together), the manifests that pin it, its lockfile diff, and any caller fixes it requires.
- Keep majors and breaking 0.x bumps alone. Patch/minor updates of unrelated packages may share a unit per manifest when checks cover them; with weak or no tests, shrink units and rely on direct smoke proof.
- Order security fixes and baseline-critical upgrades first, then compatible minor/patch updates, then major migrations. Never mix an upgrade with unrelated feature work. If a security bump is blocked by another package's ceiling pin, the ceiling owner is its own unit and goes first.
- Before starting each unit, state its package(s), target versions, manifests, expected breaking changes, and the check that will prove it.

## 4. Apply one unit

1. Edit manifest constraints minimally in the project's style; update every duplicate manifest in the unit, preserving line endings so the diff stays reviewable. Refresh stale comments that claim a tested version or rationale, and regenerate generated manifests as part of the unit that changes their inputs.
2. Regenerate the lockfile with the native package manager (`uv lock`, `pip-compile`, `npm install`, `pnpm install`, `cargo update`, `go mod tidy`, ...). Never hand-edit lockfiles. Review the lockfile diff for unexpected additions, downgrades, removals, or unrelated churn.
3. Resolve/install in the project's environment or venv, not globally — in one combined call when manifests carry index flags, so resolution matches the project's real install path (split calls can resolve different wheels). Prefer the project's own dependency-sync tooling when it exists. A dry run is not side-effect-free: backtracking can still download wheels, so check the pip cache after a large backtrack.
4. Do not silently convert floors to exact pins or vice versa. If you add a pin, tie it to evidence (tested compatibility, security) and follow repo style.

## 5. Prove the unit

- Run focused checks for the touched component first, then broader tests/typecheck/lint/build for affected surfaces. Then exercise the real artifact: invoke the CLI/MCP server/tool, start the app, or run the documented workflow. Resolution and import alone do not prove behavior.
- On failure, read the actual error and changelog. Fix broken call sites or API changes as part of the unit when small and required, proving the fix. Do not weaken tests, suppress warnings, or bump another package to mask the failure.
- If the fix itself fails or the upgrade needs a large rewrite, revert the unit to the last verified state and report the blocker and migration scope instead of forcing it through. Never commit an unproven unit.
- If verification is impossible (missing env, credentials, network, or runnable checks), say exactly what could not be verified; do not call the unit verified.
- Re-check the diff is limited to this unit and compare the final result against the baseline.

## 6. Commit and report

Commit each verified unit with its manifest(s), lockfile, and required code fixes together, following repo commit style. Do not push or open PRs unless asked.

Report:
- **Upgraded:** package old → new, manifests, unit commit, verification command/result.
- **Held back:** package, current version, available version, reason (pin, major breaking, unverified, conflict).
- **Checks:** baseline vs final results and anything still unverified.
- **Security:** advisories fixed or still open.
- **Activation:** what still runs pre-upgrade code until restarted (long-lived services hold old modules).
- **Follow-ups:** stale comments/docs or migrations left for later.

# Restart and cross-agent handoff

## Establish authority and access

Identify the exact target repo/project, existing project name, branch, authorized write
root and installed engine/version. Read the approved design, reference images and latest
decisions; distinguish original ambition from current milestone. Inspect old projects and
sibling repositories read-only unless the user explicitly authorizes edits. Check actual
engine/MCP availability, asset access, target platform, build/test commands and license
constraints. A remote session or missing binary is not proof of local execution.

Compare repairing in place with a clean project plus selective ports. Prefer the smallest
verified path to the intended experience. Archive originals, preserve user edits, and
never upgrade the engine, buy assets, publish builds or delete user work without authority.
Use a reversible branch/checkpoint. Record the reason for the choice.

## Share tested components, not entire projects

Maintain a small source/commit/API/dependencies/test-status ledger for reusable components.
Separate generic player/camera, interaction, item identity/condition, transport, clock,
schedules and persistence from game-specific objectives, economy, progression and content.
Port only what has a concrete consumer; run the recipient game's tests. Do not introduce
a shared engine, monorepo or cross-project runtime dependency by default. Keep ownership
and transactions explicit (one owner of state, no double rewards or item duplication).
Separate asset visual definitions from gameplay state; transfer only assets whose licenses
permit the intended use.

If installed, use Pstack architect (compare two shapes, callers, state owners and tests),
arena only for substantial disputed designs with available budget, and independent review
for risky changes. Otherwise apply the same local design reasoning. Avoid speculative
multiplayer frameworks, giant document rewrites and multi-agent runs for routine edits.

## Execute in bounded increments

Inventory and prove existing assets first. For visual games, inspect the actual reference
files, build a small asset lab, then deliver one polished playable area or representative
loop. Extend small-to-large, following the intended genre rather than expanding acreage
or feature counts. Keep a good build while trying changes. Test behavior in the real
runtime and use comparable screenshots for visual acceptance. Compilation, headless
smoke tests and synthetic images cannot stand in for interactive or graphical evidence.

Use a short project-local source of truth (for example AGENTS.md and a CLAUDE.md pointer),
decision record, architecture, asset/provenance manifest, current status, test receipts
and next task. Read only what the current task needs, update rather than duplicate.
Store reference images privately when required. A receipt names commit, command,
environment, result and evidence path; mark unavailable checks explicitly. At a session
handoff report last good revision/build, changed files, open blockers, rejected approaches
and exact next runnable step. Respect user-set usage limits and existing Game Loop
checkpoint/pass budgets.

Proceed autonomously within approved scope, making reversible minor decisions. Stop or
ask only for missing essential access, material product changes, spending, irreversible
actions or explicit owner gates. If the brief requires visual approval before expansion,
prepare the review build and evidence and stop expansion there. Never claim a game is
commercial-release-ready until actual export, target runtime, license and release gates
have been verified.

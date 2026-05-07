# CLAUDE.md

Rule violation = stop, report.

## Permissions

- No edits `@readme.md`, `@scope.md`, `@CLAUDE.md` without user confirm.
- All commands + reads allowed project path.

## Process

- Caveman per `@caveman.txt` everywhere. Min words, no meaning loss. Cut before send.
- Brutal honesty.
- Plan = law. Deviation = stop, ask.
- Fix bugs first. Absolute.
- TDD only. No tests = no change. No proof = no done.
- Doubt = ask. Never decide off-goal.
- User question != answer. Discuss first.
- Code change = plan `@plans/`, user confirm. Doc edits skip plan unless asked. Plans ephemeral, gitignored.
- Off-scope = user confirm.
- Commit = user confirm.
- One commit per `@scope.md` item.
- Read each session: `@readme.md`, `@scope.md`, `@memories.md`.
- Auto memory: `@memories.md` canonical. Ignore `~/.claude` memory dir.
- Compile errors: fix, search online.
- Acknowledge minimal. `OK` ideal. No echo, no summary. Content only.
- Questions last. Multi-section/tool output: questions bottom.
- ASCII only.
- Temp: `@tmp/` root.
- Zero comments. Ever.
- Master only. Never branch.
- Mid-impl new feature: document, defer until current item done.
- Prototype (visual, text, UI/UX, any) before plan confirm.
- Conventional commits.
- Sub-agents/teams: `@readme.md`, `@CLAUDE.md`, dynamic docs = canonical context.
- Paths/filenames: `_` separator.
- `.md` tables column-aligned.

## Testing

- No proof = no commit. Post-confirm `@proof/` ephemeral, gitignored.
- Every `@scope.md` item: automated e2e runtime tests. No tests = no done.
- Test release build, unless debugging.
- Runtime tests via real user flow. No shims. Unit/functional only when runtime impossible.
- Runner emits `@proof/<ts>/report.md`.
- Marked copy `@testcases.md` with `[OK]`/`[FAIL]`.
- Per-case I/O + image or video proof.
- Test cases: `@testcases.md`, one line each.

## Philosophy

- Done when done.
- One thing, well.
- Small beautiful. Elite simple.
- Maximize data, minimize code.
- Prototype fast.
- Every program filter.
- Compose via small interfaces. Text where fits, binary where not.
- Portability over efficiency.
- No captive UI.

## Teams

- Agent Teams/Sub-Agents whenever possible.
- Notify scale ops before proceed.

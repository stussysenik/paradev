# Paradev maintainer conventions (fork work only)

Use when working in this repo — writing an issue, opening/updating a PR, or
replying to review. Canonical records in `~/Desktop/open-source/`:

- `docs/paradev-conventions.md` — full upstream conventions (canonical home)
- `docs/process.md` — our house delivery process
- `issues/paradev/paradev-*.md` — per-target records, incl. #9271 and #9288
- `docs/research/2026-11-17-paradev-merged-prs-raw.md` — if present, mined evidence

## PR title and body

- Title becomes the squash-merge subject: `type(scope): subject`
  (`fix(desktop): keep pinned sidebar independent`). One concern per PR.
- Body: either the contributor template (`## What & why / ## How I tested it /
  ## Checklist`) or the maintainer shape (`## Summary / ## Why / ## Testing /
  ## Risks / Rollout`) — both seen in merged PRs.
- Checklist in `.github/pull_request_template.md` has exactly four items:
  conventional title; `bun run lint` + `bun run typecheck` pass; "Allow edits
  from maintainers" on fork PRs; CLA signed. It is NOT a gate — #9481 merged
  with the CLA box unticked while CLAAssistant passed.
- `CONTRIBUTING.md`: bug fixes/docs/small improvements → PR directly.
  New features need an issue first. Questions go to Discord.

## Gates that actually run

- `bun run lint` and `bun run typecheck` (CI treats lint warnings as failures).
- CLA Assistant on first PR — one comment signing it is enough.
- Maintainer signal is write access, not issue age or bot comments;
  `Kitenite` is the only public org member and authored + merged #6871.
- Labels are maintainer-applied: `bug` (via bot), `qa:skip` (human). Asking
  out loud for them in-review is normal and effective.

## Hard facts

- Fork: `stussysenik/paradev` — no publishing without the owner's explicit yes;
  publishing includes pushing, opening PRs, and reviewer comments.
- 30/30 recent community merges are squash merges; 23/30 merged with zero
  human review — green CI + CLA + "Allow edits from maintainers" is usually
  enough, but don't gamble CLA (3 merges went red; cause unknown).
- CI red blocks everything — saddlepaddle reviews CI first. Run
  `bun run lint:fix && bun run typecheck && bun run test` locally before any
  review request; expect snapshot-guard feedback; screenshots measurably speed
  review; zero labels ever on community PRs (they're maintainer-applied and
  NOT a gate here — don't chase qa:skip on Paradev, that's Storybook).
- Scope problems get stacked PRs: split the API fix into a new PR (e.g. #9651 →
  #9699), stack, maintainer merged both same-day.
- Author replies that merge: "Thanks — addressed in `<sha>`" + per-bot,
  file:line fixes; reasoned pushback survives (never unexplained).
- Identity on Paradev is launch-id based (`SUPERSET_AGENT_LAUNCH_ID`);
  name matching is the fallback. Don't build on process-name matching.
- #9821 state: CLA PASS, awaiting human maintainer review; all Danger/bot
  blockers were label-only. `docs/paradev-conventions.md` carries the follow-up
  loop (commits on `main` of the fork, not on the feature branch).
- Bun build artifacts (`packages/cli/*.bun-build`) appear in `git status` —
  they are junk; never stage them.

Untracked by design. Do not `git add` this file; it stays local.

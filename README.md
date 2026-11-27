# Paradev

Desktop app that runs several CLI coding agents at once, each in its own Git worktree with terminals and a diff pane.

**Reviewed 2026-11-27** · 2025-10-21 → 2026-11-16 · 5650 commits

- **What it is** — MIT-licensed desktop app, formerly Superset, wrapping Claude Code, Codex, OpenCode and other terminal agents.
- **Focus** — Run more than one agent task in a repository without hand-managing tabs and branches.
- **Learning outcome** — Create a workspace, review its patch, preview its dev server and open a PR from inside the app.
- **Innovation** — Each task gets a worktree, branch and detected ports; model calls are never proxied, and worktrees separate files without sandboxing processes or preventing conflicts.
- **Build** — 391 days, 5650 commits

## Screenshots / evidence

![Parallel workspaces](apps/marketing/public/images/readme-hero.gif)

Marketing hero GIF: two agents in separate workspaces with live diffs.

## Run

```bash
git clone https://github.com/paradevai/paradev.git
./.paradev/setup.local.sh
bun run dev
```

## Details

Prereqs: Bun 1.4.3+, Docker, `jq`, `gh`. `setup.local.sh` starts Postgres, neon-proxy and Redis via Docker and seeds `admin@local.test` / `supersetdev`; run it once per worktree. The CLI command remains `superset`.

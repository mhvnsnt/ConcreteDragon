# WORKSHOP — the control room for ConcreteDragon

**Repo:** `mhvnsnt/ConcreteDragon` (public) · **Purpose of this file:** the front door and control room. Every job in this repo starts here. · **Set up:** 2026-12-04

---

## 1. What this game is

Concrete Dragon (CD1) — "Street Brawl": an addictive mobile street brawler by Orion Enterprises LLC (that is the repo's own description). Tap combat, ragdoll KOs, battle pass, live service. Per `HANDOFF.md`, **CD1 stays the kid-friendly, colorful game it is** — the realistic urban beat-'em-up is a separate game, Concrete Dragon 2 (`mhvnsnt/ConcreteDragon2`). Do not mix them.

State of the repo at this writing (verified 2026-12-04):

- Default branch `main`, head commit `b7ffff142e519e165e17d48f99e3f6464eaf7935` (2026-11-27, merge of PR #77 — web first-load fix, 65 MB → 26 MB + loading screen at first paint).
- **0 open issues and 0 open pull requests.** The backlog is clean on paper — which makes the stale pickup doc (next bullet) the main risk.
- `HANDOFF.md` is **stale**: it is dated 2026-11-22 and still lists PRs #71 (Xbox lane) and #74 (itch page) as open. Both were merged on 2026-11-23, and PRs #76 (PULL-IN-FIRST LAW) and #77 (first-load fix) landed after it. Refreshing it is queue item #1 in `WORK_QUEUE.md`.
- **36+ branches** exist (the branch list returned by the connector was truncated): `main`, `gh-pages` (the Pages deploy target), `backup/*`, and many parked `docs/*`, `feature/*`, `content/*`, and improvement-loop branches whose PRs are already merged. Branch triage is queue item #4.
- There are **two game lines** in one repo (see §2). Which line is "the game" depends on where you read: `README.md` says the Godot project in `game/` is the game; the header of `.github/workflows/build.yml` says the Three.js single-HTML build from `game-3d/` is THE GAME that ships to Pages, and the Godot 2D web export is parked. Naming the live line per platform is queue item #3 — until then, do not delete or demote either line.

## 2. Where everything lives

| Thing | Place |
|---|---|
| Pickup doc (read first) | `HANDOFF.md` (stale — see §1; refresh is queue item #1) |
| Agent law (binding) | `AGENTS.md` — no-data-loss rules, MERGE-IT-YOURSELF LAW, ANTI-CLOBBER LAW, NO-SPARSE-COMMIT LAW, pre-made parts first, PULL-IN-FIRST LAW (2026-11-27) |
| Working method | `WORKING-METHOD.md` |
| Canonical no-data-loss text | `docs/NO-DATA-LOSS-RULES.md` |
| Design | `docs/GAME_DESIGN.md`; art direction in `ART_DIRECTION.md` |
| Docs library | `docs/` (50+ files: teardowns, research, tranche/wave notes, `GAP_AUDIT.md`, `WIRING_QUEUE.md`, `IMPROVE_LOOP_BACKLOG.md`, `PLAYTEST_QA.md`, monetization in `docs/monetization/`) |
| Shipped web game (3D) | `game-3d/` — Three.js single-HTML build: `build.mjs`, `src/`, `build/` (asset parts), `pwa/`, `qa/`, ~30 `shots-*` proof-frame folders, `ASSETS_CREDITS.md` |
| Godot project | `game/` — Godot 4 project (`project.godot`, `main.tscn`, `export_presets.cfg`, `version.txt`, `scripts/`, `ui/`, `assets/`, `fonts/`, `LICENSES.md`). Its web export is parked (artifact only); its Android APK/AAB exports are part of CI |
| Other lanes | `jam/`, `tools/` (incl. `tools/ci/set_version.py`, used by CI), `xbox-shell/` (the merged Xbox lane: Gamepad API + UWP shell), `assets/` (root asset store) |
| Publishing | `docs/PUBLISHING.md` — no-store first: itch.io + Ko-fi + sideload APK; Play unlocks at $25 earnings |
| CI | `.github/workflows/` — see `PIPELINES.md` |
| This workshop set | `WORKSHOP.md`, `BOARD.md`, `WORK_QUEUE.md`, `PIPELINES.md`, `TOOLCHAIN.md`, `AGENT_WORKFLOW.md`, `INDUSTRY_STANDARD.md` |

## 3. Reading order for any new job

1. `HANDOFF.md` — what is done, what is stuck, what the goal is. Read it knowing it is stale (see §1) until queue item #1 lands.
2. `AGENTS.md` — the law. No-data-loss, merge-it-yourself, anti-clobber, no-sparse-commit, pull-in-first. Do not work against it.
3. This file, then `BOARD.md` (claim your work), `WORK_QUEUE.md` (what is next), `PIPELINES.md` and `TOOLCHAIN.md` (how it builds and with what).
4. The `docs/` file for your exact lane before you touch that lane (`docs/GAME_DESIGN.md` for design, `docs/WIRING_QUEUE.md` / `docs/IMPROVE_LOOP_BACKLOG.md` for build lanes).

## 4. The boss's rules (apply to every job here)

- **The boss is the boss.** Direct, plain words, work and results first. Report what landed, with proof — never claim "done" without evidence you actually checked.
- **Stabilization before new features.** A stale pickup doc, an unverified CI, or an unnamed live line gets fixed before anything new gets built. The queue in `WORK_QUEUE.md` is ordered that way on purpose.
- **Branch → PR → merge, always.** Never push to `main` directly. Add-only, zero-conflict PRs, no force pushes (`HANDOFF.md` §4). When a PR is clean, green, and deletion-free, merge it yourself — the boss does not hand-merge PRs (MERGE-IT-YOURSELF LAW, `AGENTS.md`).
- **CD1 stays kid-friendly and colorful.** If a change would make it otherwise, stop and ask. The realistic rework lives in ConcreteDragon2, never here.
- **Big binaries are tracked by checksum manifest, not by faith.** No committed checksum manifest exists in this repo today — closing that gap is queue item #5.
- **Credentials never get committed.** Real secrets live in GitHub repo secrets (CI uses `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_ALIAS`, `ANDROID_KEYSTORE_PASSWORD` — names only, never values, in any doc or commit).
- **No deletions without the check.** Read the deletion list before every commit and merge. Two CI guards enforce this on PRs (see `PIPELINES.md`); `AGENTS.md` (Anti-Clobber Law) is the full text.
- **Proof is the boss's eye and playtest.** The quality gate is the money gate: content fires only on builds passing his eye/playtest (`HANDOFF.md` §3). Proof frames live in `game-3d/shots-*/` and `game-3d/qa/`.

## 5. How a job starts and ends

**Start:** read in the order above → check `BOARD.md` for active claims → add your claim row → take the top unblocked item from `WORK_QUEUE.md` (or the job the boss named) → cut a feature branch.

**End:** the PR gates green (see `PIPELINES.md`) → PR body filled to the repo's instruction-gate template (`.github/pull_request_template.md`) → merged only when it merges cleanly, CI is green, and the deletion list is clean → claim row on `BOARD.md` closed with the state you left behind → `HANDOFF.md` updated in the same PR if the state of the game changed.

If any step cannot be done, say which one, why, and what would unblock it. A named blocker with a next step is a result; silence is not.

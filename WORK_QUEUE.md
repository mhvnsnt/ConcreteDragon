# WORK QUEUE — what gets done next in ConcreteDragon, in order

**Repo:** `mhvnsnt/ConcreteDragon` (public) · **Purpose of this file:** the ordered queue. Stabilization first, new features after. Take the top unblocked item; do not skip down the list because a lower item looks more fun. · **Set up:** 2026-12-04

Every item says **why**, the **proof** that counts as done, and its **status**. An item is only done when its proof exists and was checked — not when the work was started.

---

## 1. Refresh HANDOFF.md — it is stale and it is the pickup doc

- **Why:** `HANDOFF.md` (dated 2026-11-22) is the first file every agent reads, and it is wrong in checkable ways: §2 and §5 list PR #71 (Xbox lane) and PR #74 (itch page draft) as open/in-progress, but both merged on 2026-11-23 (merge commits `a2b86bf6…` and `51c3cd57…`). It also predates PR #76 (PULL-IN-FIRST LAW) and PR #77 (first-load fix, current `main` head `b7ffff142e519e165e17d48f99e3f6464eaf7935`). Live state today: **0 open issues, 0 open PRs**. An agent resuming from HANDOFF as written would chase two finished PRs and miss the current head.
- **Proof:** `HANDOFF.md` updated in a normal branch → PR → merge: open-PR list matches GitHub (none), the DONE list includes #71/#74/#76/#77, the "where we're at" section matches current `main`, and the next-step line (Step 3 style blend) is confirmed or corrected.
- **Status:** Not started. First because every other job in this repo starts by reading this file.

## 2. Confirm CI is green on current main

- **Why:** The Build workflow (`.github/workflows/build.yml`) runs on pushes to `main`, and the last push was the PR #77 merge on 2026-11-27. Whether that run — Godot import + APK/AAB exports, the Node 24 3D build, and the Pages deploy — finished green was **not readable** during the 2026-12-04 inventory (the connector did not surface check-run results). Nobody should say "CI is green" until a run on head `b7ffff142…` (or newer) has been seen green. Note also what CI does *not* cover: `build.yml` does not run on pull requests at all, so a PR's only build evidence today is local.
- **Proof:** A workflow run on current `main` with all three jobs (build, build-3d, deploy-web) green, linked from the PR or log that closes this item — or a named, exact failure recorded here with the unblock step.
- **Status:** Not started. CI state today is honestly **unknown**, not green.

## 3. Name the live line per platform — README and CI tell two different stories

- **Why:** `README.md` says "Built with Godot 4" and "The Godot project lives in `game/`", and presents the Pages link as "the latest build". The header of `.github/workflows/build.yml` says the opposite for web: `dist/concrete-dragon.html` — the Three.js single-HTML build from `game-3d/` — is "THE GAME" deployed to Pages, and the Godot web export is "parked… NOT deployed" because the owner rejected the 2D direction as the shipped game (2026-10-06). At the same time, the Android APK/AAB that CI produces come from the Godot project in `game/`. So which project is the mobile game, and which is the web game, is genuinely ambiguous in the repo's own words — and an agent editing the wrong line wastes real work.
- **Proof:** One short ruling, written where a new agent will find it (README + this set's `PIPELINES.md`/`TOOLCHAIN.md` updated to match): per platform (web/Pages, Android sideload, future store), which project is live, which is parked, and what "parked" means for edits. This needs the boss's call if the code does not settle it.
- **Status:** Not started. Needs the boss's call.

## 4. Triage the 36+ branches

- **Why:** The branch list (connector returned 36+ entries before truncation) includes `gh-pages` (live deploy target — keep), `backup/box-2026-10-14-…` (a backup — keep per no-data-loss), and many lanes whose PRs already merged: `fix/web-first-load-20261127` (#77), `grok/pull-in-first-law-20261127` (#76), `handoff-20261122` (#75), `docs/sourcing-rule` (#72's line), plus parked `feature/*`, `content/*`, and improvement-loop branches with no open PR. With 0 open PRs, every non-`main` branch is either merged, parked on purpose, or abandoned — and nobody can tell which from the list alone.
- **Proof:** A triage table (in a PR or issue): each branch labelled merged / parked-on-purpose / abandoned, checked against its PR or last commit. Deletions happen only after, in a separate step, with backup + the boss's approval per the no-data-loss rules in `AGENTS.md`. Nothing is deleted by the triage itself.
- **Status:** Not started.

## 5. Committed checksum manifest for the big binaries

- **Why:** The boss's rule is that big binaries are tracked by checksum manifest. No checksum manifest was found in the root, `game/`, `game-3d/`, or `docs/` listings read for this inventory. The repo carries real binary weight — model/asset parts under `game-3d/build/`, root `assets/`, Godot assets in `game/assets/` — and provenance today is credits-only (`game-3d/ASSETS_CREDITS.md`, `game/LICENSES.md`), which says where things came from but not whether the bytes on disk are the bytes that were verified.
- **Proof:** A SHA-256 manifest for the large binaries committed to the repo, generated from a full clone, with the file count and total size recorded next to it.
- **Status:** Not started.

## 6. Give game-3d a real test gate, and consider a build check on PRs

- **Why:** `game-3d/package.json`'s only script is the npm placeholder `"test": "echo \"Error: no test specified\" && exit 1"` — the shipped game's package has no working test command at all. The one real automated test suite in the repo is the instruction-gate's own unit tests (`.github/scripts/test_instruction_gate.py`, run by `instruction-gate.yml` on PRs). Separately, `build.yml` triggers only on pushes to `main` (paths `game/**`, `game-3d/**`, `tools/ci/**`), so broken game code can sit in a PR with green guard checks and only fail after merge.
- **Proof:** A `test` script in `game-3d/` that runs something real (the build itself at minimum: `node build.mjs` plus a load check of the output), and a written decision on adding a PR-triggered build job to `build.yml` — landed, or declined with the reason recorded here.
- **Status:** Not started.

## 7. Step 3 style blend → Step 4 finisher and crowd (game features — after 1–6 are moving)

- **Why:** This is the game's own stated road, from `HANDOFF.md` §3: Step 0 (start-flow) and Step 2 (fight-verbs) are landed and merged; Step 3 style blend is the next owed work, then Step 4 finisher and crowd. They come after the stabilization items above per the boss's rule — and because item #3 decides which game line they land in.
- **Proof:** Per `HANDOFF.md`: the work landed branch → PR → merge, with proof frames in `game-3d/shots-*/` (the repo's standing pattern) that the checker actually looked at.
- **Status:** Not started. Step 5 (owner playtest) follows Step 4 and is the boss's gate — lanes do not self-pass it.

## 8. Land this workshop set

- **Why:** This document and its six companions only help if they are in the repo, on `main`, where agents actually read.
- **Proof:** `WORKSHOP.md`, `BOARD.md`, `WORK_QUEUE.md`, `PIPELINES.md`, `TOOLCHAIN.md`, `AGENT_WORKFLOW.md`, `INDUSTRY_STANDARD.md` present at repo root on `main`, via branch → PR → merge, no deletions.
- **Status:** In progress (drafted 2026-12-04; the `BOARD.md` claim row is already written).

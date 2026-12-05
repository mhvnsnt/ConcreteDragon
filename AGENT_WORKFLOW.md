# AGENT WORKFLOW — how agents work in ConcreteDragon

**Repo:** `mhvnsnt/ConcreteDragon` (public) · **Purpose of this file:** the working method for any agent doing a job in this repo. It pulls this repo's own laws together in one place — it does not replace them. The binding texts are `AGENTS.md`, `HANDOFF.md`, `WORKING-METHOD.md`, and `docs/NO-DATA-LOSS-RULES.md`. · **Set up:** 2026-12-04

---

## 1. Before you touch anything

1. Read `HANDOFF.md` first — it is the pickup doc. Know that it is stale right now (dated 2026-11-22; see `WORKSHOP.md` §1) until `WORK_QUEUE.md` item #1 lands.
2. Read `AGENTS.md` — the law: no-data-loss rules, MERGE-IT-YOURSELF LAW, ANTI-CLOBBER LAW, NO-SPARSE-COMMIT LAW, pre-made parts first, PULL-IN-FIRST LAW.
3. Read `WORKSHOP.md` and claim your work on `BOARD.md` — one row, before your first edit. `HANDOFF.md` §7 is explicit: check what other agents are already doing before starting anything; never start a duplicate session.
4. Take the job from `WORK_QUEUE.md` (top unblocked item) or the job the boss named. Resume from the stated next step — never restart, never re-derive finished work.
5. Check the tree you are standing on: recent commits on your area, open PRs that touch it, and that your checkout is complete (no sparse/partial tree — see §4).

## 2. The shape of every job

**Feature branch + PR for everything.** The repo's own rule (`HANDOFF.md` §4): "Branch → PR → merge, always. Never push to main directly. Add-only, zero-conflict PRs, no force pushes."

1. **Branch** from current `main`. Name it for the job.
2. **Build in small, finished steps.** Land work in the repo as it completes — no temp storage, nothing left only in a scratch folder (the no-temp-storage law, `HANDOFF.md` §4). Checkpoint as you go: the repo is the save; resume, never restart.
3. **Run the checks for your lane** (see `PIPELINES.md`): for `game-3d/` work, `npm ci && node build.mjs` locally (there is no working test command today — say so in the PR rather than claiming one ran); for `game/` work, a headless Godot import at minimum. For anything visual, proof frames you actually looked at, filed under `game-3d/shots-*/` — that is this repo's standing pattern.
4. **Open the PR using the repo's template** (`.github/pull_request_template.md`). The instruction gate will fail it otherwise: verbatim owner instruction, the method he specified, the method actually used, deviations (`none` or each with his approval link), proof paths in backticks that exist in the diff or the repo, self-check ticked. A docs-only PR may use the `docs-only` label instead — only if every changed file is `.md`.
5. **Merge it yourself when — and only when — all of these are true** (MERGE-IT-YOURSELF LAW, `AGENTS.md`): GitHub says MERGEABLE, CI green, both deletion guards clean, and the build passes. Never merge a draft PR, and never merge a PR the boss explicitly excluded. A red, conflicting, or lossy PR stays open with a comment naming the blocker. Do not leave a clean, green PR sitting for the boss to merge by hand.
6. **After merge:** close your `BOARD.md` claim with the state you left, and update `HANDOFF.md` in the same PR if the state of the game changed.

## 3. The content rules that shape the work

- **CD1 stays kid-friendly and colorful.** The realistic urban rework is Concrete Dragon 2, a different repo. No CD2 systems get pulled back into CD1 without the boss's say-so (`HANDOFF.md` §1). If a change would break this, stop and ask.
- **Pull in first, pre-made parts first.** Before building anything from scratch, search for and pull in complete existing work — the repo's own lanes, the shared TRIPPEDD animation hub, existing tools and kits (PULL-IN-FIRST LAW + pre-made parts rule, `AGENTS.md`). The PR must say what was searched. Hand-building is only for the gaps nothing existing covers.
- **Real source only.** Every part comes from the actual source code and files, wired up fully. No hand-tooled lookalikes (`HANDOFF.md` §4).
- **Originals stay untouched.** The PR #77 pattern is the model: compressed copies went into `game-3d/build/assets-mo/`, originals stayed in `build/assets/`. Work on copies.

## 4. Tree and history discipline

- **Own the tree.** Never commit from a working tree you did not fully populate or verify. Before committing, compare against the branch you started from. A tree missing files you did not delete is damaged — do not sweep it into history.
- **No sparse-commit.** Never commit or push from a sparse or partial checkout; it silently deletes everything it cannot see (NO-SPARSE-COMMIT LAW — written after a sister repo's main was wiped that way).
- **No history rewriting.** No force-push, no rebase/amend of pushed work, no branch or asset deletion without a backup and the boss's approval (`docs/NO-DATA-LOSS-RULES.md`).
- **Read your deletions before every commit and every merge.** Every deleted file must be one your task meant to delete, named in the commit message. A deletion you cannot explain is a hard stop (ANTI-CLOBBER LAW — written after a 54,456-file wipe in a sister repo). Two CI guards enforce the same rule on PRs.
- **Conflicts: keep both sides.** Resolve by keeping and integrating both sides' work — nothing lost, nothing clobbered (MERGE-IT-YOURSELF LAW). If keeping both sides is impossible, stop and name the conflict; do not pick a winner silently.
- **Push incrementally.** Small, finished steps land as they complete; do not sit on a giant uncommitted tree.

## 5. Secrets

- **Credentials never get committed.** CI's Android signing uses repo secrets (`ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_ALIAS`, `ANDROID_KEYSTORE_PASSWORD`) — an agent may write those names, never a value, into a file, doc, PR, or report. The workflow's debug-keystore fallback exists precisely so no real key is needed for internal testing.
- **No-data-loss rules require a gitleaks-clean merge** (`AGENTS.md` §1). Note honestly: no gitleaks workflow was found among the four workflows read for this set — so today that check is a local step the agent runs and reports, not a CI gate. If you cannot run it, say so in the PR instead of claiming it was run.

## 6. How to report to the boss

- **Plain, simple words.** Lead with what he can see: what changed in the game, what to open, what happens next. Keep code and file talk to the minority, and translate it when it is needed.
- **Proof, not process.** "Done" means there is evidence: a PR link, gate output, a screenshot actually viewed. The quality gate is his eye and his playtest (`HANDOFF.md` §3) — lanes do not self-pass it.
- **Failures first and honestly.** If something is blocked, name the exact blocker, the exact error, and the one step that unblocks it. A blocker named early is useful; a blocker hidden behind a cheerful summary is not.
- **Update the pickup doc.** If the state of the game changed, `HANDOFF.md` changes in the same PR — that is how the next agent resumes instead of restarting.

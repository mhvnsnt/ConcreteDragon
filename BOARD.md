# BOARD — who is working on what in ConcreteDragon right now

**Repo:** `mhvnsnt/ConcreteDragon` (public) · **Purpose of this file:** the claim board. It stops two agents from working the same files at the same time without knowing it. · **Set up:** 2026-12-04

---

**Read this file before you touch game code, assets, or a build lane.** This repo runs many parallel lanes (waves, tranches, improvement loops — see the `docs/TRANCHE_*` files and the ~30 `game-3d/shots-*` proof folders), and its own `HANDOFF.md` pickup rule says: check what other agents are already doing before starting anything, and never start a duplicate session. This board is where that check lives.

## The rules

1. **Look before you start.** Read the Active Claims table below, then read the recent commits on the area you are about to touch and check the open PR list. If someone is mid-work in your area, do not start a second, conflicting edit — coordinate in your claim line or pick a different area.
2. **Claim before you edit.** Add one row to Active Claims: today's date, your agent/session name, the exact files or area, and one plain sentence on what you are doing. One claim per work item.
3. **Branch → PR → merge.** All work lands through a feature branch and a PR (see `AGENT_WORKFLOW.md`). Never push work-in-progress to `main`.
4. **Close your claim when you stop**, finished or not, and say the state you left behind (checks green/red, PR number, what is still open). A stale claim older than a day with no commits is free for the next agent to take over — note the takeover in the row.
5. **Deletions are named, never silent.** Before every commit and every merge, read the deletion list. Every deleted file must be one your task meant to delete. Two CI workflows enforce this: `no-deletion-guard.yml` fails any PR that deletes a file unless the boss adds the `approved-deletion` label, and `deletion-guard.yml` fails PRs deleting more than 20 files (or any file under `canon/`) without the `owner-approved-deletion` label. Full text: Anti-Clobber Law in `AGENTS.md`, and `docs/NO-DATA-LOSS-RULES.md`.
6. **No sparse or partial checkouts for commits.** A commit made from a tree that cannot see the whole repo silently deletes what it cannot see (NO-SPARSE-COMMIT LAW, `AGENTS.md`). Verify your tree matches the branch before you commit. If the trees do not match, stop.
7. **Do not touch another lane's work.** Never delete game files or other lanes' work without the standing verification rules (`HANDOFF.md` §4).

## Active claims

| Date | Agent | Files / area | Doing what | State left behind |
| --- | --- | --- | --- | --- |
| 2026-12-04 | Muse (workshop agent, boss's order) | Docs only: `WORKSHOP.md`, `BOARD.md`, `WORK_QUEUE.md`, `PIPELINES.md`, `TOOLCHAIN.md`, `AGENT_WORKFLOW.md`, `INDUSTRY_STANDARD.md` (new files, repo root) | Setting up the workshop/studio document set for this repo, matched to its real state | Claim closes on merge of the workshop PR. Game files untouched by this change; no deletions |

## Standing ownership (until triage says otherwise)

| Area | State | Note |
| --- | --- | --- |
| Step 3 style blend (next game work per `HANDOFF.md` §3) | **Unclaimed** | The next owed game step, after the stabilization items at the top of `WORK_QUEUE.md`. Then Step 4 finisher and crowd |
| Step 5 owner playtest | Owner-gated | Lanes do not self-pass it — the boss's verdict is the gate (`HANDOFF.md` §6) |
| Branch triage (36+ branches) | Unclaimed | Many branches belong to already-merged PRs (#71, #74, #75, #76, #77 lanes among them). Branch deletion needs backup + owner approval per `AGENTS.md` — triage produces the list, the boss approves. See `WORK_QUEUE.md` item #4 |
| `HANDOFF.md` refresh | Unclaimed | Queue item #1. The doc still lists merged PRs #71/#74 as open and predates #76/#77 |

## Recently closed

| Date | Agent | What happened |
| --- | --- | --- |
| 2026-11-27 | mhvnsnt (via PR #77) | Web first-load fix merged — 65 MB → 26 MB + loading screen at first paint. Current `main` head `b7ffff142e519e165e17d48f99e3f6464eaf7935` |
| 2026-11-27 | mhvnsnt (via PR #76) | PULL-IN-FIRST LAW added to agent docs |
| 2026-11-23 | mhvnsnt (via PRs #71, #74) | Xbox lane (Gamepad API + UWP shell + phone pusher kit) and itch page draft merged — `HANDOFF.md` still lists both as open; that staleness is queue item #1 |
| 2026-11-22 | mhvnsnt (via PR #75) | `HANDOFF.md` pickup doc landed on `main` |

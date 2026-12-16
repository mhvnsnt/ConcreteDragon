# AGENTS.md

Instructions for every AI agent working in this repo.

## No-data-loss rules (MANDATORY)
Read and follow [`docs/NO-DATA-LOSS-RULES.md`](docs/NO-DATA-LOSS-RULES.md) (canonical: mhvnsnt/agent-ops). No force-push, no rebase/amend of pushed work, no history rewrite, no branch/asset deletion without backup + owner approval, PRs only, empty D-filter + gitleaks + green CI before merge, push incrementally, keep WORKLOG, back up and sha256-verify before disk cleanup, never touch other agents' or Muse's work.


## MERGE-IT-YOURSELF LAW (owner 2026-10-15)
"Stop leaving things open for me to merge... I don't like to manually handle PRs."
When a PR satisfies ALL merge conditions (GitHub says MERGEABLE, CI green, no-deletion guard clean, gitleaks clean, build passes), MERGE IT — do not leave it open for the owner. He does not want to manually handle PRs.
The merge must be CLEAN and NON-DESTRUCTIVE: merge commits, never rebase/squash/force-push; resolve conflicts by keeping both sides' work — nothing lost, nothing clobbered, nothing destroyed on either side. Verify the merged result still builds and passes tests before calling it done.
A PR that is red, conflicting, or would lose work stays OPEN with a comment naming the blocker — but the default for a clean, green PR is MERGE, never "leave it for the owner."
Carve-outs (standing owner decisions, not overridden): never merge a DRAFT PR; never merge a PR the owner explicitly excluded.

---

## ANTI-CLOBBER LAW (owner 2026-10-17)
Propagated to ConcreteDragon 2026-10-23 via the idle merge lane (PR flow, docs-only).
Canonical text: mhvnsnt/agent-ops `docs/ANTI-CLOBBER-LAW.md`. The full 5-law text follows verbatim.
Supersedes open PRs #60 and #61 (the earlier anti-clobber pair, blocked on the instruction-gate).

# ANTI-CLOBBER LAW (owner 2026-10-17)

## The incident
On 2026-10-17, commit `cd3bf38` ("DXMMII limb system", branch `feat/dxmmii-limb-system`,
merged via PR mhvnsnt/western-heart#221) deleted **54,456 files** against **105 legitimate
additions**. The agent committed from a working tree that was missing tens of thousands of
files; `git add -A` swept every missing file in as a deletion. The commit message said
nothing about deletions. Nobody checked the deletion list before committing or merging.

The 105 additions were the agent's real work (all under `tools/limb-system/dxmmii/`).
Everything deleted was recovered from git history — but it should never have happened.

How a tree gets gutted (any one of these is enough):
- Working in a directory that isn't a complete clone (partial checkout, interrupted
  clone, or files removed to "save disk").
- A cleanup process, VM replacement, or another lane deleting files out from under
  the working tree.
- The agent itself deleting directories it didn't think it needed.

In every case the failure is the same: `git add -A` turns "files missing from my
tree" into "files deleted from the repo", silently.

## The law

1. Read your deletions before every commit. Run `git status` and
   `git diff --cached --name-status`. Every deleted file must be something your task
   meant to delete. If you see deletions you can't explain, STOP. Do not commit.
   Assume your environment is corrupted — do not try to "fix" it by committing.
2. Never `git add -A` or `git commit -a` in a tree you didn't fully populate yourself.
   If you didn't clone it and watch it finish, verify the tree is complete first —
   compare file counts against the remote branch. A tree missing files turns every
   missing file into a deletion the second you stage everything.
3. Say what you deleted, in the commit message. If you delete files, the message names
   the directories or file types and why. If the message says one thing and the diff
   shows 50,000 deletions, that's a hard failure — do not push it.
4. Deletion circuit breaker. Any deletion outside your task's scope blocks the commit.
   "My task touches 10 files but the commit deletes 500" is never fine. Stop and
   report instead of committing.
5. The merger checks the deletion list. Before merging any PR, read what it deletes
   and match it against the task. Deletions the task doesn't explain block the merge.
   A giant diff's deletions are never "probably fine."

## Co-authors
Written with the full agent team per the owner's TEAM RELAY LAW and ALL-AGENTS-WORKFLOW
LAW: Aider (rule 1 wording, the "assume your environment is corrupted" framing, and the
hallucinated-deletion gap behind rule 3), Copilot (rule 1 `name-status` inspection, rule 4's
clear stop condition). Cline was unresponsive at drafting time (its free-tier API hung);
proceeded without it per the workflow law's exception clause.

## Propagation
This law is appended to every mhvnsnt repo's `AGENTS.md`, each via branch → PR → merge
per the MERGE-IT-YOURSELF LAW. This file is the canonical text; repo copies reference it.

---

## NO-SPARSE-COMMIT LAW (owner 2026-10-23 — the cape-jones #219 main wipe)
NEVER commit or push from a sparse/partial checkout. A missing-file tree turns `git add -A`
into a silent repo wipe the moment you stage everything (this is exactly how cape-jones
main was wiped in PR #219 on 2026-10-23: the commit was built from an incomplete
checkout and the missing files were staged as deletions).

Before any commit from a non-full clone, VERIFY the working tree against the branch's
real tree: diff the root listing, or compare tree SHAs (`git rev-parse HEAD^{tree}`
vs the remote). If anything is missing, STOP — do not commit.

Default recovery: revert the merge commit (`git revert -m 1 <merge-sha>`) and re-add
the branch's real payload. When in doubt, build the commit via the Git Data API from
verified tree SHAs instead of trusting a local checkout.

GOTCHA: `gh`'s `-f content=@file` does NOT expand `@file` for the blobs API —
base64 the file explicitly (e.g. `base64.b64encode`) and pass `encoding: "base64"`.

## Sourcing rule (Mars, 2026-11-19)

"Anytime there's things that aren't in my Steam library just remember just go get them from wherever else they can be gotten from."

"I own like hundreds of games on Xbox and anytime I mention certain games you just have to go get them because I own so many games that are like on disc and on Xbox and there's no way to actually get them to you but you have to go use the games in the commercial files and the actual source anyway."

## Pre-made parts first (Mars, 2026-11-20)

Don't hand-build what already exists and works well. Before decoding/decrypting/reverse-engineering/building anything from scratch, go get the pre-made part from wherever it already exists and work FROM it.

Mars's machine metaphor: "you don't build a battery for a machine or a cog for a machine from scratch you order it online and you just replace the cog."

Spend the work on the innovative parts, not re-doing what's already well-built. Source categories: commercial games; open source; closed-source teardowns; fan translation / ROM hacking scene; modding community; fan-made tools and docs; decompilations (decomps) and recompilations (recomps); community knowledge (Xentax/ZenHAX, TCRF, wikis, FAQs, archive.org).

## PULL-IN-FIRST LAW (owner order, Nov 27 2026)
Never hand-tool or build from scratch anything that already exists. Before writing new code, assets, rigs, animations, tools or pipelines, search for and pull in complete existing work in full: commercial/industry-standard tools the owner owns (e.g. Toon Boom Harmony), open-source engines, templates, kits and add-ons, mocap/animation libraries, and already decoded or deciphered formats and data (the owner's reverse-engineering and teardown repos, Tekken 7 Steam files, community modding tools). Wire them in instead of rebuilding. Hand-building is allowed only for the parts nothing existing covers, and the PR must say what was searched. Licensing: decoded commercial game data stays in private repos for reference; anything shipped or sold must use owned, licensed or open-licensed pieces.

<!-- STANDING-RULES-2026-12-16 -->
## Standing rules (owner, 2026-12-16 — correct by default, never make him repeat these)

- 2D IS 2D, 3D IS 3D LAW (user, 2026-12-16): across all show/cartoon/anime repos, 2D and 3D versions stay separate unless he merges them. Some shows are 2D-only, some 3D-only, some (e.g. Cape Jones) have both. 2D means real 2D animation: drawings, Grease Pencil rigs, generated images/frames and video made the 2D way. 3D means real 3D models/rigs animated the 3D way. Never present 3D from a flat angle or 2.5D as the 2D version, and never present 2D/2.5D as the 3D version. Higgsfield/Kling 4.5/Wan/GPT-6.3 Astra (reel 2026-12-16) get researched, pulled in and wired into all show/cartoon/anime repos under this law: generated video is a 2D-route tool (panels/frames to shots, Grease Pencil cleanup/rigs) and, for 3D shows, previz/reference/inserts only; final 3D stays real 3D rigs in Godot/Blender.

- FINISH FIRST LAW (user, 2026-12-16, all games/shows/everything): agents keep building pipelines, tests, inventories and fixes around the work instead of finishing anything; an animator/studio would have finished Episode 1 by now, AI is supposed to help not hinder, and he has nothing finished to show. From now on every project drives ONE locked-scope finished thing first (rough cut episode, playable match/build) with draft-first proof he can watch/play, polish after. No new pipeline/inventory/perfection lane may jump ahead of the finishable deliverable; reports lead with the finished/watchable/playable thing or exactly what blocks it.

- READY BEFORE CREDITS (user, 2026-12-16): never spend generation credits/money until everything is ready first (script locked, model sheets, start/end frames, prompts, voice, edit timeline) and shown to him; jumping the gun and spending to do it wrong is the failure he keeps catching. Prefer free top-level routes that do as good or better (open weights, daily free tiers) before paid credits.

- ACCOUNTS/TOOLS WIRED INTO REPOS (user, 2026-12-16): everything that can go into show/game work (tools, accounts he authorises, credit routes, top industry-standard method) gets wired directly inside the repos as a non-secret registry/pipeline pack, so he never has to repeat "go get this, go use this, find the best way" to agents again. He has Google AI Pro Flow credits, including a second Google account Marquise Whitaker Gmail account with way more Flow/Veo credits; Higgsfield free account holds 10 welcome credits untouched. No passwords/credential values in repos, ever; saved logins stay in Secure Vault, agent clicks Google/account/Continue.

- CORRECT BY DEFAULT (user, 2026-12-16): work should be done so correct that all he has to do is come in with new ideas. He should not still be repeating something said three months ago a hundred times a day. Every standing rule is applied without being re-asked, checked against the repos/memory/registry before acting and before reporting; if he has to repeat a rule, that is an agent failure to record and fix permanently, not a new instruction.

Tools/accounts registry: docs/higgsfield-anime-pipeline/TOOLS_AND_ACCOUNTS.md in show repos (Flow Pro primary incl. Marquise Whitaker Gmail Pro pool, Higgsfield free 10cr held). Anti-slop: locked model sheets, storyboard start/end frames, Frames-to-Video + Ingredients, one action per short shot, draft-select-retake, Grease Pencil cleanup, edit/sound/captions; never one-prompt text-to-video as finished shot.
<!-- /STANDING-RULES-2026-12-16 -->

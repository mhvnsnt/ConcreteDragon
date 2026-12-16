# HANDOFF — Concrete Dragon (CD1)

**Last updated: 2026-11-22 (America/New_York).**
**Repo:** `mhvnsnt/ConcreteDragon` (PUBLIC), default branch `main`.
**Purpose of this file:** any agent that picks up work here reads this FIRST, then the linked docs. It states what we've done, where we're at, and what we're working toward — so the owner can say "go to this repo, pick up the work" and you just know. Update this file in the same PR whenever the state changes (add, don't delete).

## 1. What this repo is

Concrete Dragon 1 — the kid-friendly, colorful game. A mobile street brawler: tap combat, ragdoll KOs, battle pass, live service. By Orion Enterprises LLC.

**CD1 stays the kid-friendly, colorful game it is.** The realistic urban beat-'em-up is a SEPARATE game — Concrete Dragon 2, in `mhvnsnt/ConcreteDragon2`. Do not mix them: no realistic-humanoid rework lands here, no CD2 systems get pulled back into CD1 without his say-so.

## 2. Where we're at

### DONE
- **Step 0 start-flow — landed and merged.**
- **Step 2 fight-verbs — landed and merged.**
- **Sourcing rule docs (2026-11-19, PR #72 merged, 51f57ab).**
- **Pre-made parts first rule (2026-11-20, PR #73 merged, 678cd1c).**
- **Releases:** `wrestling-moves-local-20261023` (2026-10-24), `guardian-archive-20261018` (2026-10-18).

### IN PROGRESS
- **Xbox lane (open PR #71).** Gamepad API support + self-updating UWP shell + phone pusher kit. Open, not merged.
- **Itch page draft (open PR #74).** Itch page draft + setup notes. Open, not merged.

### BLOCKED
- **Nothing hard-blocked.** The remaining steps (Step 3, Step 4, Step 5) are owed work, not blocks — see §3.

## 3. What we're working toward

**The goal in order:** Step 3 style blend → Step 4 finisher and crowd → Step 5 owner playtest. Then the itch page (#74) and the Xbox lane (#71) land when he says so.

**The bar:** the game stays kid-friendly and colorful; tap combat feels addictive; ragdoll KOs land; battle pass and live service work. Proof is his eye and his playtest — the quality gate is the money gate: content fires only on builds passing his eye/playtest.

## 4. Standing rules that apply here

- **Branch → PR → merge, always.** Never push to main directly. Add-only, zero-conflict PRs, no force pushes.
- **Checkpoint-and-save law:** CHECKPOINT.md first, update after every step; the repo is the save; resume, never restart.
- **No-temp-storage law:** nothing in /tmp or any wipeable location, ever. Everything goes straight into the repo or a durable folder the second it exists.
- **No-gaps / solve-it law:** a gap or block is never the end of the work — route-switch until it's done or every reasonable route is exhausted with exact errors recorded.
- **Real-source-only:** every part comes from the actual source code and files, wired up fully. No hand-tooled lookalikes.
- **Pre-made parts first (owner, 2026-11-20):** pull working parts before building anything from scratch.
- **CD1 stays kid-friendly.** The realistic rework lives in ConcreteDragon2, never here.
- **Never kill in-progress work.** Never delete game files or other lanes' work without the standing verification rules.
- **Sign-in standing approval:** Google/Gmail (fmmg.mars@gmail.com) and GitHub (mhvnsnt) are blanket-approved forever. Never ask him to do sign-in steps himself.

## 5. Key files and paths

| What | Where |
|---|---|
| Game source + start flow + fight verbs | Repo root / game source (see README) |
| Sourcing rule / pre-made-parts-first docs | Docs landed with PRs #72 / #73 |
| Releases | `wrestling-moves-local-20261023`, `guardian-archive-20261018` |
| Open PRs | #71 Xbox lane: Gamepad API + UWP shell + phone pusher kit · #74 Itch page draft + setup notes |

## 6. Open decisions needing the owner

- **Itch page (#74):** publish the draft page, or hold? His call.
- **Xbox lane (#71):** land the Gamepad/UWP work, or hold? His call.
- **Step 5 owner playtest:** when he plays it, his verdict is the gate — lanes do not self-pass it.

## 7. How to pick up

1. Read this HANDOFF.md first, then the README in the repo.
2. Check what other agents are already doing before starting anything (never start a duplicate session).
3. Resume from the stated next step — Step 3 style blend is the next owed work. Never restart, never re-derive finished work.
4. Land work branch → PR → merge, add-only. Stage finished work to the repo as it lands.
5. Update this HANDOFF.md in the same PR when the state changes. Verify with your own eyes before claiming anything done. CD1 stays kid-friendly — if a change would make it otherwise, stop and ask.

<!-- STANDING-RULES-2026-12-16 -->
## Standing rules (owner, 2026-12-16 — correct by default, never make him repeat these)

- 2D IS 2D, 3D IS 3D LAW (user, 2026-12-16): across all show/cartoon/anime repos, 2D and 3D versions stay separate unless he merges them. Some shows are 2D-only, some 3D-only, some (e.g. Cape Jones) have both. 2D means real 2D animation: drawings, Grease Pencil rigs, generated images/frames and video made the 2D way. 3D means real 3D models/rigs animated the 3D way. Never present 3D from a flat angle or 2.5D as the 2D version, and never present 2D/2.5D as the 3D version. Higgsfield/Kling 4.5/Wan/GPT-6.3 Astra (reel 2026-12-16) get researched, pulled in and wired into all show/cartoon/anime repos under this law: generated video is a 2D-route tool (panels/frames to shots, Grease Pencil cleanup/rigs) and, for 3D shows, previz/reference/inserts only; final 3D stays real 3D rigs in Godot/Blender.

- FINISH FIRST LAW (user, 2026-12-16, all games/shows/everything): agents keep building pipelines, tests, inventories and fixes around the work instead of finishing anything; an animator/studio would have finished Episode 1 by now, AI is supposed to help not hinder, and he has nothing finished to show. From now on every project drives ONE locked-scope finished thing first (rough cut episode, playable match/build) with draft-first proof he can watch/play, polish after. No new pipeline/inventory/perfection lane may jump ahead of the finishable deliverable; reports lead with the finished/watchable/playable thing or exactly what blocks it.

- READY BEFORE CREDITS (user, 2026-12-16): never spend generation credits/money until everything is ready first (script locked, model sheets, start/end frames, prompts, voice, edit timeline) and shown to him; jumping the gun and spending to do it wrong is the failure he keeps catching. Prefer free top-level routes that do as good or better (open weights, daily free tiers) before paid credits.

- ACCOUNTS/TOOLS WIRED INTO REPOS (user, 2026-12-16): everything that can go into show/game work (tools, accounts he authorises, credit routes, top industry-standard method) gets wired directly inside the repos as a non-secret registry/pipeline pack, so he never has to repeat "go get this, go use this, find the best way" to agents again. He has Google AI Pro Flow credits, including a second Google account Marquise Whitaker Gmail account with way more Flow/Veo credits; Higgsfield free account holds 10 welcome credits untouched. No passwords/credential values in repos, ever; saved logins stay in Secure Vault, agent clicks Google/account/Continue.

- CORRECT BY DEFAULT (user, 2026-12-16): work should be done so correct that all he has to do is come in with new ideas. He should not still be repeating something said three months ago a hundred times a day. Every standing rule is applied without being re-asked, checked against the repos/memory/registry before acting and before reporting; if he has to repeat a rule, that is an agent failure to record and fix permanently, not a new instruction.

Tools/accounts registry: docs/higgsfield-anime-pipeline/TOOLS_AND_ACCOUNTS.md in show repos (Flow Pro primary incl. Marquise Whitaker Gmail Pro pool, Higgsfield free 10cr held). Anti-slop: locked model sheets, storyboard start/end frames, Frames-to-Video + Ingredients, one action per short shot, draft-select-retake, Grease Pencil cleanup, edit/sound/captions; never one-prompt text-to-video as finished shot.
<!-- /STANDING-RULES-2026-12-16 -->

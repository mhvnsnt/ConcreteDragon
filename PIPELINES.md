# PIPELINES — how ConcreteDragon builds, checks, and ships

**Repo:** `mhvnsnt/ConcreteDragon` (public) · **Purpose of this file:** the build/release pipeline **as it actually is** in the repo today. Anything proposed but not yet real is labelled **PROPOSED** so nobody mistakes a plan for a working gate. · **Set up:** 2026-12-04

---

## 1. The two build lines

This repo has two game projects, and CI builds both on every push to `main`:

| Line | Project | Build | Output |
|---|---|---|---|
| 3D web (shipped to Pages) | `game-3d/` (Three.js) | Node 24: `npm ci`, then `node build.mjs` | `game-3d/dist/concrete-dragon.html` (single HTML) + `game-3d/dist/pwa/` |
| Godot | `game/` (Godot 4.7.2) | Headless Godot exports in the `barichello/godot-ci:4.7.2` container | Parked 2D web export (artifact only, **not** deployed), Android APK `dist/street-brawl.apk`, Android AAB `dist/street-brawl.aab` |

Which line is "the game" per platform is not settled in the repo's own words — see `WORK_QUEUE.md` item #3. The pipeline facts above are what CI does today, whichever line you favour.

## 2. CI — `build.yml` ("Build Concrete Dragon")

- **Triggers:** push to `main` with paths `game/**`, `game-3d/**`, `tools/ci/**`, or the workflow file itself; plus manual `workflow_dispatch`. **It does not run on pull requests.**
- **Job `build`** (working directory `game/`):
  1. Checkout (`actions/checkout@v4`), Godot headless import.
  2. Keystore setup: release keystore from repo secrets (`ANDROID_KEYSTORE_BASE64` / `ANDROID_KEYSTORE_ALIAS` / `ANDROID_KEYSTORE_PASSWORD` — names only) if present; otherwise a generated debug keystore, which the workflow itself calls "fine for internal testing".
  3. Install Godot 4.7.2 export templates; set version via `tools/ci/set_version.py` — version name = `game/version.txt` + run number, version code = 1000 + run number (always increasing, as app stores require).
  4. Configure the Java SDK path for the Android export.
  5. Exports: Web (parked 2D, uploaded as artifact `godot-2d-web-parked`), Android APK, Android AAB (uploaded as artifact `street-brawl-android`).
- **Job `build-3d`:** Node 24 (npm cache keyed on `game-3d/package-lock.json`), `npm ci` in `game-3d/`, `node build.mjs`, uploads artifact `concrete-dragon-3d` (the HTML + PWA files).
- **Job `deploy-web`** (needs both jobs): downloads the 3D artifact, renames `concrete-dragon.html` to `index.html`, moves the PWA files (manifest, service worker, icons) to the site root so the service-worker scope covers the game, and deploys to GitHub Pages with `peaceiris/actions-gh-pages@v4` (publishes to the `gh-pages` branch).
- **Play the result:** https://mhvnsnt.github.io/ConcreteDragon/ (per `README.md`, auto-updates every push).

### CI state, honestly

Whether the run for current `main` (head `b7ffff142e519e165e17d48f99e3f6464eaf7935`, the PR #77 merge) finished green is **not verified** — check-run results were not readable in the 2026-12-04 inventory. `WORK_QUEUE.md` item #2 exists to turn that unknown into a verified green (or a named failure).

## 3. PR gates — the three guard workflows

These run on pull requests (the Build workflow does not):

| Workflow | Trigger | Rule |
|---|---|---|
| `no-deletion-guard.yml` | PR opened/synchronize/reopened/labeled/unlabeled | Fails if the PR deletes **any** file, unless the PR carries the `approved-deletion` label (the boss adds it). Diffs base…head with `--diff-filter=D` |
| `deletion-guard.yml` | PRs against `main`, and pushes to `main` | Fails if a change deletes **more than 20 files**, or **any** file under `canon/`, unless the PR carries the `owner-approved-deletion` label |
| `instruction-gate.yml` | PR opened/edited/synchronize/reopened/labeled/unlabeled/ready_for_review | The PR body must prove the boss's named method was used — see §4. Runs its own unit tests first (`.github/scripts/test_instruction_gate.py`) |

## 4. The instruction gate (read this before opening any PR)

`.github/pull_request_template.md` defines six required sections, checked by `.github/scripts/instruction_gate.py`:

1. **Owner instruction (verbatim quote)** — the boss's exact words, not a paraphrase.
2. **Method the owner specified** — the tool/technique/process he named.
3. **Method actually used** — must match the line above after normalisation, or the difference must be listed under Deviations.
4. **Deviations** — exactly `none`, or one bullet per deviation, each with an owner-approval link or `#ref`.
5. **Proof** — paths in backticks; every path must exist in the PR's diff or in the repo.
6. **Self-check** — the checkbox ticked (`[x]`).

**Docs-only shortcut:** a PR that changes only `.md` files may instead carry the `docs-only` label — the gate then passes if (and only if) every changed file ends in `.md`. Empty or placeholder sections fail the PR either way you go without the label.

## 5. Local pipeline

| Step | Command | Notes |
|---|---|---|
| Build the 3D game | `cd game-3d && npm ci && node build.mjs` | Exactly what CI's `build-3d` job runs. Output in `game-3d/dist/` |
| Test (3D) | `npm test` in `game-3d/` | **Broken placeholder** — the npm default stub that prints "Error: no test specified" and exits 1. There is no working test command for the shipped game today (queue item #6) |
| Godot import/export | `godot --headless --import --path game/`; exports per `game/export_presets.cfg` | What CI's `build` job runs, in the Godot CI container. Presets: Web, Android APK, Android AAB |
| Gate self-test | `python3 -m unittest discover -s .github/scripts -p 'test_instruction_gate.py'` | The repo's one real automated test suite — it tests the PR gate, not the game |

## 6. Release / publishing pipeline

- **Web:** every push to `main` auto-deploys the 3D build to GitHub Pages (job `deploy-web`, §2). That is the live game.
- **Android:** APK (sideload) and AAB (future store upload) are built by CI and kept as run artifacts. The publishing strategy is no-store first — itch.io + Ko-fi + sideload APK; Play unlocks at $25 earnings (`README.md`, `docs/PUBLISHING.md`).
- **Versioning:** version name from `game/version.txt` + CI run number; version code 1000 + run number. Note this versioning lives on the Godot line; the 3D line's `game-3d/package.json` still says version `1.0.0` (see `TOOLCHAIN.md`).
- **GitHub releases on record:** `wrestling-moves-local-20261023` (2026-10-24) and `guardian-archive-20261018` (2026-10-18), per `HANDOFF.md` §2 — not re-verified against the Releases API in this inventory.

## 7. PROPOSED additions (not real yet — do not cite as gates)

1. **PROPOSED — build check on PRs.** Add a PR trigger (or a lighter build-only job) so game code is proven to build before merge, not after. Today a PR can be green on all three guards and still break the build.
2. **PROPOSED — a real `game-3d` test.** Replace the placeholder stub with the build + a headless load check of `dist/concrete-dragon.html` (the repo already depends on `puppeteer-core` — see `TOOLCHAIN.md`). This is queue item #6.
3. **PROPOSED — committed-manifest check.** After queue item #5 lands a checksum manifest, add a CI step that regenerates it and fails on drift.

Each proposal needs its own PR. Until merged, they are plans, not pipeline.

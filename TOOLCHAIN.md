# TOOLCHAIN — the tools ConcreteDragon is built with

**Repo:** `mhvnsnt/ConcreteDragon` (public) · **Purpose of this file:** every tool in the chain, with the version the repo itself declares. Versions below come from files read on 2026-12-04 (`game-3d/package.json`, `.github/workflows/build.yml`) — if a version is not declared there, this file says so instead of guessing. · **Set up:** 2026-12-04

---

## 1. The shipped web line — `game-3d/` (Three.js single-HTML)

| Tool | Version (per `game-3d/package.json`) | Used for |
|---|---|---|
| Three.js | `^0.169.0` | The 3D game itself — the build deployed to GitHub Pages |
| esbuild | `^0.24.2` | Bundling, driven by `game-3d/build.mjs` |
| meshoptimizer | `^1.3.0` | Mesh compression — the first-load fix (PR #77) ships meshopt-compressed model copies under `game-3d/build/assets-mo/` |
| @gltf-transform/core, /extensions, /functions | `^4.5.1` | GLB processing in the build/asset tools |
| puppeteer-core | `^23.11.1` | Headless-browser QA captures (the `game-3d/shots-*` proof frames and `game-3d/qa/`) |
| Node.js | **24** (CI: `actions/setup-node@v4`) | Runs `build.mjs`; local Node version is not pinned in the repo (no `engines` field) |
| npm | lockfile-committed | `game-3d/package-lock.json` is in the repo; CI runs `npm ci` |

Package facts, honestly: `game-3d/package.json` is named **`kit`**, version `1.0.0`, empty description, license ISC, `main: index.js` — it reads like the template the line started from, not a finished package file. Its only script is the placeholder `test` stub (see `PIPELINES.md` §5). Cleaning this up is part of `WORK_QUEUE.md` item #6.

## 2. The Godot line — `game/` (Godot 4)

| Tool | Version | Used for |
|---|---|---|
| Godot | **4.7.2** (CI env `GODOT_VERSION`; container `barichello/godot-ci:4.7.2`) | The `game/` project: `project.godot`, `main.tscn`, `scripts/`, `ui/` |
| Export templates | 4.7.2 stable, downloaded by CI from the Godot GitHub release | Web / Android APK / Android AAB exports per `game/export_presets.cfg` |
| Java JDK | distro default in the CI container (`default-jdk-headless` if missing) | Android export; CI writes the SDK path into the Godot editor settings |
| Android keystore | repo secrets, or a generated debug keystore as fallback | Signing the APK/AAB. Secret **names**: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_ALIAS`, `ANDROID_KEYSTORE_PASSWORD` — values never appear in docs or commits |
| `tools/ci/set_version.py` | in-repo (Python 3) | Stamps version code/name + keystore into the export config at build time |

Per `README.md`, this line is "Built with Godot 4" and its web export is parked; per `build.yml`, its APK/AAB exports still ship from CI. Which line owns which platform is queue item #3 in `WORK_QUEUE.md`.

## 3. CI / repo tooling

| Tool | Where | Used for |
|---|---|---|
| GitHub Actions | `.github/workflows/` | `build.yml` (build + Pages deploy), `deletion-guard.yml`, `no-deletion-guard.yml`, `instruction-gate.yml` — see `PIPELINES.md` |
| `peaceiris/actions-gh-pages@v4` | `build.yml` deploy job | Publishes the 3D web build to the `gh-pages` branch |
| `.github/scripts/instruction_gate.py` + `test_instruction_gate.py` | Python 3, stdlib only | The PR instruction gate and its unit tests (run in CI on every PR) |
| `.github/scripts/bump_version.py` | in-repo | Version bumping helper (present in `.github/scripts/`; its exact call sites were not traced in this inventory) |
| PWA kit | `game-3d/pwa/` | Manifest, service worker, icons — moved to the site root at deploy time so the service worker covers the game |

## 4. Asset and proof tooling

- `game-3d/build/` — the asset parts the build assembles, including `assets-mo/` (meshopt-compressed, 512px-texture copies made by the PR #77 first-load fix; the originals stay untouched in `build/assets/`).
- `game-3d/ASSETS_CREDITS.md` — where the 3D line's assets came from (e.g. the CC-BY enemy models named in PR #77). Credits, not checksums.
- `game/LICENSES.md` — the Godot line's license record.
- `game-3d/shots-*/` (~30 folders) and `game-3d/qa/` — proof frames per feature/wave; the repo's standing visual-proof pattern.
- Animation follows the shared TRIPPEDD animation pipeline — `README.md` points at the hub docs (`3D-CROSSOVER.md`, `ANIMATION-PLAYBOOK.md`, `PIPELINE-CHECKLIST.md`, `TOOLKIT.md`) and says: reference the hub, do not duplicate its content here.
- `xbox-shell/` — the merged Xbox lane (PR #71): Gamepad API support + self-updating UWP shell + phone pusher kit.
- `jam/` and root `tools/` — jam material and repo tools (incl. `tools/ci/`). Their full contents were not inventoried file-by-file for this set.

## 5. What is NOT in the chain (verified absent from the files read)

- **No root `package.json`** and no root build file — all Node tooling lives under `game-3d/`.
- **No lint or format tool** declared in `game-3d/package.json` (no ESLint/Prettier dependency or config was read).
- **No test framework** for either game line — the only tests in the repo are the instruction gate's Python unit tests.
- **No dependency pinning for local work** beyond the committed `package-lock.json`; no `engines` field anywhere read.

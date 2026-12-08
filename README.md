<p align="center">
  <img src="docs/logo.png" width="96" alt="PocketBunty logo">
</p>

<h1 align="center">PocketBunty</h1>

<p align="center"><b>Build apps on your phone by chatting with AI. No laptop needed.</b></p>

<p align="center">
  <a href="https://github.com/iamd2epak/pocketbunty/releases/download/v2.3/PocketBunty-2.3.apk">
    <img src="https://img.shields.io/badge/Download%20APK-v2.3-1B6B4A?style=for-the-badge&logo=android&logoColor=white" alt="Download PocketBunty APK">
  </a>
  <br>
  <sub>Android 8+ · 3 MB · <a href="https://github.com/iamd2epak/pocketbunty/releases/latest">All releases</a></sub>
</p>

PocketBunty is an Android app: tell the AI what you want ("make a todo website", "fix this error") and it
writes the code, runs it and builds the APK for you. Everything runs on your own phone through Termux.

This repo holds the app's releases and the Termux setup it uses. The app's own code is private.

## Screenshots

<p align="center">
  <img src="docs/screenshots/1-home.jpg" width="160" alt="Home">
  <img src="docs/screenshots/2-new-project.jpg" width="160" alt="New project">
  <img src="docs/screenshots/3-chat.jpg" width="160" alt="Chat with the AI">
  <img src="docs/screenshots/4-add-to-chat.jpg" width="160" alt="Add to chat">
</p>
<p align="center"><sub>Home · New project · Chat · Add files, skills, MCP</sub></p>

<p align="center">
  <img src="docs/screenshots/5-terminal.jpg" width="160" alt="Terminal">
  <img src="docs/screenshots/6-build-apk.jpg" width="160" alt="Build APK">
  <img src="docs/screenshots/7-ai-settings.jpg" width="160" alt="AI providers">
  <img src="docs/screenshots/8-settings.jpg" width="160" alt="Settings">
</p>
<p align="center"><sub>Terminal · Build APK · AI providers · Settings</sub></p>

## Install
1. **Termux** from [GitHub](https://github.com/termux/termux-app/releases/latest) (`…universal.apk`) or
   F-Droid. The Google Play version of Termux can't run the AI coder.
2. **PocketBunty**: tap **Download APK** above, or get it from the [latest release](https://github.com/iamd2epak/pocketbunty/releases/latest)
   and install it (allow "Install unknown apps" for your browser when asked).
3. Open PocketBunty and follow Setup: it copies one command, you paste it in Termux. That's it.

**Updates:** the app tells you when a new version is out (Settings → App updates checks by hand).
Updates install over the old app; your projects and logins stay. Each release lists the APK's SHA-256.

**Privacy:** no account, no ads, no tracking. Your code and keys stay on your phone; only what you send
to the AI provider and GitHub you pick leaves it.

## Setup command
The app copies this for you. Run it once in Termux:

```sh
bash <(curl -fsSL https://raw.githubusercontent.com/iamd2epak/pocketbunty/main/v2/setup.sh)
```

It sets up only the bridge (Termux packages, Python, `v2/server.py`) so the Termux part is short;
then the app installs git, the GitHub CLI and the AI coder **OpenCode** (pinned 1.19.5, runs directly
in Termux, no proot) in the background with `v2/env.sh`. Safe to run again. Everything lives in the
hidden folder `~/.pocketbunty`. To reconnect the app later, type `pocketbunty` in Termux.

## What's here
| Path | What it is |
|---|---|
| `v2/setup.sh` | Termux setup (bridge only; `--full` also runs env.sh), then links the app |
| `v2/env.sh` | git, GitHub CLI, OpenCode and `agent.py` (run by the app after linking, and to repair) |
| `v2/server.py` | The bridge: listens on `127.0.0.1` only, every request needs the app's private token |
| `v2/agent.py` | The app's link to OpenCode (chat runs, providers, API keys, logins). Tests: `v2/tests/` |
| `config/app-update.json` | Newest app version, links, and versions that must update (read by the app) |
| `config/recommended-models.json` | Models shown first ("Recommended") in the model picker |
| `build/build-apk.sh` | The **Build APK** script (checks, push, GitHub Actions workflow, link) |
| `scripts/`, `server/` | Old jcode setup for app versions before 2.0. To be removed |

## For maintainers
Files under `config/` and `build/` reach every install without an app update.

- **New app release:** create the GitHub release first (tag `v<version>`, asset `PocketBunty-<version>.apk`,
  SHA-256 in the notes), then point `config/app-update.json` → `latest` at it and update the
  **Download APK** link and badge at the top of this README. To stop an old version,
  raise `min_version_code` or list it in `blocked_version_codes`.
- `build/build-apk.sh`: when you change it, raise `version=` on its first line. Keep `protocol=1` unless
  the `@@` lines it prints change. The app ignores a copy that is cut off, has another protocol, or is
  older than the one bundled in the app.
- `v2/agent.py`: run `PB_OPENCODE=<opencode binary> python3 -m unittest tests.test_agent` in `v2/` before
  pushing. Phones pick up the new copy on the next app start.

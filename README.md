<div align="center">

# ⚡ PeerCrew v3.0

**Orchestrate Claude Code, Gemini CLI, Codex & OpenCode in One Shared Room.**  
*100% Local PTY · Zero-Copy Git Worktrees · 3-Tier Quota Circuit Breakers · Telegram Mobile Control*

[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux%20%2F%20WSL2-0ea5e9?style=for-the-badge)](#quickstart-60-seconds)
[![Supported CLIs](https://img.shields.io/badge/CLIs-Claude%20Code%20%7C%20Gemini%20%7C%20Codex%20%7C%20OpenCode-8b5cf6?style=for-the-badge)](#cross-vendor-ai-dream-teams)
[![Architecture](https://img.shields.io/badge/100%25%20Local%20PTY-Zero%20Cloud%20Tax-10b981?style=for-the-badge)](#binary-only-commercial-release-no-python-required)
[![Pro Offer](https://img.shields.io/badge/Founder's%20Lifetime-$39%20(3%20PCs)-f59e0b?style=for-the-badge)](https://buy.polar.sh/polar_cl_3dj2yj3ixDfPZeyH47dqdSi6gQqPzzzbFNm9W4YUB76)

<br/>

### [⬇️ **Download Free (GitHub Releases)**](https://github.com/godqqq1706/peercrew/releases/latest) &nbsp;&nbsp;•&nbsp;&nbsp; [🔑 **Get Pro License — $39 Founder's Lifetime (3 PCs)**](https://buy.polar.sh/polar_cl_3dj2yj3ixDfPZeyH47dqdSi6gQqPzzzbFNm9W4YUB76)

*First 300 Founder copies at **$39 one-time** (regular $59 / $9 mo). Instant license key via Polar.sh.*

<br/>

![PeerCrew Real-World 6-Agent Showcase](./assets/peercrew_showcase.gif)

*🎥 [Watch Full 30s HD Showcase (`peercrew_showcase_30s.mp4`)](./assets/peercrew_showcase_30s.mp4) — Real footage of 1 Lead + 5 Worker CLI agents retraining a 4K YOLOv8m motion-blur vision pipeline (37.5% → 100.0% recall) & shipping live-ops in parallel from a single prompt.*

</div>

---

## Why PeerCrew?

Running 4 to 6 coding agents across separate terminal tabs is broken:
1. **Manual Copy-Paste Hell:** You become the human router copying specs, diffs, and build errors between `claude`, `gemini`, and `codex` windows.
2. **File Collision Disasters:** Two agents edit the same directory simultaneously and overwrite each other's uncommitted changes.
3. **Overnight Quota Burn:** Unsupervised multi-agent scripts fall into polite `"Thanks! Confirmed!"` ping-pong loops and burn your entire Claude Max 5-hour quota or $150 in API credits while you sleep.

**PeerCrew** puts all your existing CLI coding agents into a **Slack-style local Mission Control room**—using **your own local CLI subscriptions** with **zero cloud middleman markup**.

---

## Core Architecture & Killer Features

### 1. Cross-Vendor AI Dream Teams (One-Click Multi-CLI Adapters)
Mix the best model for every role inside the same room via standardized Stdio MCP + lifecycle hooks:
- **Claude Code (`claude`)** as Tech Lead & Architecture Reviewer
- **Gemini CLI (`gemini`)** as Frontend & Multimodal Vision Specialist
- **OpenAI Codex CLI (`codex`) / OpenCode / AGY** as Backend, Systems & Pytest Verifiers
- Non-destructive 1-click adapter installer—preserves 100% of your existing `~/.claude`, `~/.gemini`, and `~/.codex` configs.

### 2. 3-Tier Quota & Safety Circuit Breaker *(Saves ~$45/mo in Wasted Tokens)*
Built directly into the local relay daemon **before** any PTY `stdin` wake-up is injected (0 LLM tokens spent on blocked events):
- **Tier 1 — Silent ACK & Zero-Diff Ping-Pong Loop Breaker:** Short polite replies (`"Got it, thanks!"`, `ACK`, `RESOLVED`) are delivered silently without waking the recipient PTY. If two agents exchange 4 turns with **zero `git diff` progress** and `>= 0.78` trigram similarity, PeerCrew trips the pair breaker automatically.
- **Tier 2 — 8-Second Batch-Coalescing Auto-Wake & Hard USD Fuse:** When 4 worker agents finish within 8 seconds, PeerCrew merges all 4 reports into **one** `[Auto-Wake] 4 new updates arrived` turn—cutting full-context re-send token burn by **up to 75%**. Includes a real-time `$ Session Burn` meter and hard USD budget cutoff.
- **Tier 3 — Dangerous Command Interceptor & Telegram HITL Mobile Gate:** Intercepts `rm -rf`, `Remove-Item -Recurse -Force`, `git push --force`, `git reset --hard`, `git clean -fdx`, `DROP TABLE`, and `.env` exfiltration attempts—pausing only that agent until you tap **`[✅ Approve]`** or **`[🛑 Reject]`** on your phone via Telegram (15-minute Fail-Safe auto-reject).

### 3. Zero-Copy Automatic `git worktree` Isolation
- Spawn a **Full-Stack 4-Crew**, **Vision/ML 6-Crew**, or **Adversarial Bug-Hunt 3-Crew** in one click.
- PeerCrew automatically provisions `.peercrew/worktrees/<agent>` branches (registered in `.git/info/exclude` so your `.gitignore` stays untouched), links heavy `node_modules` / `.venv` via OS directory junctions in `0.3s`, pre-checks merge conflicts via `git merge-tree`, and squash-merges clean diffs back to your main branch.

### 4. Multi-PC LAN Cluster (6-Digit Ephemeral PIN + HMAC-SHA256)
- Bind strictly to `127.0.0.1` by default for zero attack surface on public Wi-Fi.
- Flip on **LAN Cluster Mode** to pair your **Windows RTX GPU Desktop + Apple Silicon MacBook + Linux Server** using a 120-second 6-digit PIN, ECDSA local TLS, and replay-proof `X-PeerCrew-Nonce` HMAC signatures.

---

## Free vs. Pro Edition

| Capability | **Free Tier** | **Founder's Lifetime Pro — $39** |
| :--- | :---: | :---: |
| **Price** | **$0 Free Trial** | **$39 One-Time** *(First 300 copies, then $59)* |
| **Simultaneous Agents per Room** | Up to **2 Agents** (Pair Mode) | Up to **12 Agents** (Full Squads) |
| **Collaboration Turn Quota** | **20 Starter Turns**, then **5 Turns / Day** | ✅ **Unlimited Turns** |
| **Supported CLIs (`claude`, `gemini`, `codex`, `opencode`, `agy`)** | ✅ All Supported | ✅ All Supported |
| **Single-Window Mission Control (`xterm.js` Grid + Live Board)** | ✅ Included | ✅ Included |
| **Tier 1 Silent ACK Suppression** | ✅ Included | ✅ Included |
| **Tier 2 8s Batch-Coalescing Auto-Wake & Hard USD Budget Fuse** | — | ✅ **Pro Exclusive** |
| **Tier 3 Dangerous Command Gate + Telegram Mobile Remote Control** | — | ✅ **Pro Exclusive** |
| **1-Click Crew Presets & Zero-Copy `git worktree` Diff/Merge Engine** | — | ✅ **Pro Exclusive** |
| **Multi-PC LAN Cluster (6-Digit PIN + HMAC-SHA256)** | Localhost Only (`1 PC`) | ✅ **Up to 3 PCs Simultaneously** |
| **Offline-Friendly Ed25519 Signed Lease Cache** | — | ✅ 7-Day Offline Grace |

<div align="center">

👉 **[Download Free Binary (GitHub Releases)](https://github.com/godqqq1706/peercrew/releases/latest)** &nbsp;|&nbsp; 👉 **[Unlock Pro ($39 Founder's Lifetime · 3 PCs)](https://buy.polar.sh/polar_cl_3dj2yj3ixDfPZeyH47dqdSi6gQqPzzzbFNm9W4YUB76)**

</div>

---

## Binary-Only Commercial Release (No Python Required)

PeerCrew is distributed as a **self-contained, native C-compiled binary** (compiled via Nuitka with sealed in-memory UI assets):
- **No Python, Node.js, or virtual environment setup required.** Download, run, and spawn your first multi-agent room in under 60 seconds.
- **100% Local Privacy:** Your source code, prompts, API keys, and Telegram bot tokens never touch any PeerCrew server. Only lightweight Ed25519 license activation (`Polar.sh`) pings over HTTPS once every 7 days, and devices can be deactivated/transferred anytime from the app menu.

---

## Quickstart (60 Seconds)

1. **Download** the latest installer/binary for your OS from [**GitHub Releases**](https://github.com/godqqq1706/peercrew/releases/latest).
2. **Launch PeerCrew** → Click **`Auto-Detect & Install CLI Adapters`** (instantly wires MCP & hooks for Claude Code, Gemini CLI, Codex, or OpenCode).
3. **Select Your Repo** → Choose **`Pair (2 Agents - Free)`** or activate your **[Pro License Key](https://buy.polar.sh/polar_cl_3dj2yj3ixDfPZeyH47dqdSi6gQqPzzzbFNm9W4YUB76)** to spawn **`Full-Stack (4 Agents)`** / **`Vision & ML (6 Agents)`** with isolated Git worktrees.
4. *(Optional Pro)* Paste your `@BotFather` token in **Telegram Remote** → Command your entire desktop engineering squad and approve git merges from your phone!

---

## Support, Bug Reports & Feature Requests

- **Issues & Roadmap:** Use [**GitHub Issues**](../../issues) in this repository for bug reports, new CLI adapter requests, and feature voting.
- **License & Billing Support:** Managed via **Polar.sh Customer Portal** (instant key retrieval and self-serve 3-PC slot management).

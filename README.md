<div align="center">

# ⚡ PeerCrew v3.0

**Build a Vendor-Free In-House AI System Maintenance & Integration Ecosystem.**  
*1 Permanent AI Specialist per Repo (Claude Code · Codex · Gemini CLI) Collaborating Over Local PTYs to Maintain, Co-Develop & Test Cross-System Features*

[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux%20%2F%20WSL2-0ea5e9?style=for-the-badge)](#quickstart-60-seconds)
[![Supported CLIs](https://img.shields.io/badge/CLIs-Claude%20Code%20%7C%20Gemini%20%7C%20Codex%20%7C%20OpenCode-8b5cf6?style=for-the-badge)](#cross-vendor-ai-dream-teams)
[![Ecosystem ROI](https://img.shields.io/badge/Maintenance%20%26%20SI%20Vendors-$0%20In--House%20AI%20Ecosystem-10b981?style=for-the-badge)](#the-ai-maintenance--integration-ecosystem)
[![Pro Offer](https://img.shields.io/badge/Founder's%20Lifetime-$39%20(3%20PCs)-f59e0b?style=for-the-badge)](https://buy.polar.sh/polar_cl_3dj2yj3ixDfPZeyH47dqdSi6gQqPzzzbFNm9W4YUB76)

<br/>

### [⬇️ **Download Free (GitHub Releases)**](https://github.com/godqqq1706/peercrew/releases/latest) &nbsp;&nbsp;•&nbsp;&nbsp; [🔑 **Get Pro License — $39 Founder's Lifetime (3 PCs)**](https://buy.polar.sh/polar_cl_3dj2yj3ixDfPZeyH47dqdSi6gQqPzzzbFNm9W4YUB76)

*First 300 Founder copies at **$39 one-time** (regular $59 / $9 mo). Instant license key via Polar.sh.*  
*🇰🇷 [한국어 AI 전담 유지보수·연동 생태계 도입 백서 (외주 유지보수 대체 · ERP · 그룹웨어 · 앱 · UTM 협업 개발)](./docs/ENTERPRISE_CASE_STUDIES.md)*

<br/>

![PeerCrew v3.0 Actual Application UI — AI Maintenance Ecosystem](./assets/01_zero_extra_dev_cost_roi.png)

*⚡ **Real `PeerCrew v3.0` Application UI:** Each system repo (**ERP** · **Groupware** · **External Android App** · **Network UTM Firewall**) runs its own dedicated local CLI coding agent (`Claude Code` · `Codex` · `Gemini CLI`) in the left PTY terminal while negotiating API contracts, firewall rules, and integration builds in the right Relay Room.*

</div>

---

## 🏢 The AI Maintenance & Integration Ecosystem
### *Replace External Maintenance Vendors with Permanent System-Dedicated AI Specialists*

In real businesses, every system—**Internal ERP**, **Groupware Portal**, **External Service Android App**, and **Company Network UTM Firewall**—traditionally requires its own maintenance vendor or siloed team. Whenever users need a new feature that connects two or more systems, companies get hit with massive SI integration quotes and weeks of vendor finger-pointing—while stuffing all repositories into 1 monolithic AI prompt pollutes context and breaks legacy features.

**PeerCrew establishes an autonomous in-house AI Maintenance Ecosystem:**
1. **1 System = 1 Permanent AI Maintainer:** Each AI stays anchored inside its own codebase, becoming a deep, unpolluted specialist that handles daily maintenance and protects legacy functionality.
2. **AI-to-AI Cross-System Feature Co-Development:** When you request a new user feature spanning multiple systems, your AI maintainers negotiate specs, write UI/API/UTM code in parallel, debug integration errors together, and deliver verified builds at **$0 external vendor cost**.

### Ecosystem Case 1: Co-Developing User Features Across ERP, Groupware & External Android App
<div align="center">

![Case 1: Cross-System Feature Co-Development](./assets/02_case1_erp_groupware_android.png)

</div>

- **Development Goal:** *"Build a new user-facing 'Order & Approval Status' screen in the external Android app, fully integrated with internal ERP order modules and the Groupware employee e-approval inbox."*
- **Autonomous Engineering Collaboration:** **ERP Maintainer AI (`codex`)** checks legacy regression safety and codes `ExternalOrderApi.java`; **Groupware Maintainer AI (`claude`)** extends `ApprovalInbox.tsx` and `AutoDraftApi.ts`; **Android AI (`gemini`)** & **DMZ Gateway AI (`claude`)** code `OrderScreen.kt` and `EmpNoMaskFilter.ts`—jointly catching and fixing an ISO date serializer mismatch during integration builds!

---

### Ecosystem Case 2: ERP Maintainer AI ↔ Network UTM Maintainer AI ↔ External API Maintainer AI
<div align="center">

![Case 2: ERP + Network UTM + External API Feature & Firewall Dev](./assets/03_case2_erp_api_utm_network.png)

</div>

- **Development & Provisioning Goal:** *"Extend ERP's internal inventory inquiry feature into a secure external partner API, author least-privilege company UTM firewall rules, and pass security & functional E2E tests."*
- **Zero Dev-vs-Network Finger-Pointing:** **ERP AI** codes `PartnerStockController (:8443)` and **External API AI** codes `partner_router.py`. When integration `pytest` hits a `504 Timeout` + IPS payload drop, **Network UTM Maintainer AI** diagnoses the trace, authors the exact DNAT/ACL & IPS rule config, requests **1-tap Telegram Admin `[✅ Approve]`**, and verifies both `200 OK` delivery and `100%` unauthorized port blocking!

> 📖 **Read the full Bilingual Ecosystem Whitepaper (한국어 / EN):** [**`docs/ENTERPRISE_CASE_STUDIES.md`**](./docs/ENTERPRISE_CASE_STUDIES.md)

---

## Core Architecture & Killer Features

### 1. Cross-Vendor AI Dream Teams (One-Click Multi-CLI Adapters)
Assign the best model as the permanent maintainer for each system via standardized Stdio MCP + lifecycle hooks:
- **Claude Code (`claude`)** for Groupware Workflows, Network UTM Policy Configs & Architecture
- **OpenAI Codex CLI (`codex`) / OpenCode / AGY** for Core ERP Transactions, DB Migrations & Test Suites
- **Gemini CLI (`gemini`)** for Android/Mobile UI, External APIs & Multimodal Pipelines
- Non-destructive 1-click adapter installer—preserves 100% of your existing `~/.claude`, `~/.gemini`, and `~/.codex` configs.

### 2. 3-Tier Quota & Safety Circuit Breaker *(Saves ~$45/mo in Wasted Tokens)*
Built directly into the local relay daemon **before** any PTY `stdin` wake-up is injected (0 LLM tokens spent on blocked events):
- **Tier 1 — Silent ACK & Zero-Diff Ping-Pong Loop Breaker:** Short polite replies (`"Got it, thanks!"`, `ACK`, `RESOLVED`) are delivered silently without waking the recipient PTY. Zero-diff trigram detection freezes unproductive loops automatically.
- **Tier 2 — 8-Second Batch-Coalescing Auto-Wake & Hard USD Fuse:** Merges burst updates from sibling maintainers into **one** `[Auto-Wake]` turn—cutting full-context re-send token burn by **up to 75%**.
- **Tier 3 — Dangerous Command Interceptor & Telegram HITL Mobile Gate:** Intercepts UTM firewall commits, `rm -rf`, `git push --force`, `DROP TABLE`, and `.env` reads—pausing only that maintainer until you tap **`[✅ Approve]`** or **`[🛑 Reject]`** on Telegram.

### 3. Zero-Copy Automatic `git worktree` Isolation
- Need multiple sub-specialists inside a **single** repository too? Spawn isolated `.peercrew/worktrees/<agent>` branches in `0.3s` with zero-copy OS junctions for `node_modules` / `.venv` and pre-checked `git merge-tree` squash merges.

### 4. Multi-PC LAN Cluster (6-Digit Ephemeral PIN + HMAC-SHA256)
- Bind strictly to `127.0.0.1` by default, or link up to **3 PCs** over LAN (e.g., ERP Dev Server + Network Admin PC + Mobile Dev Laptop) via 6-digit PIN + replay-proof `HMAC-SHA256`.
- Live 0ms UI switching across **English (`EN`)**, **Korean (`한국어`)**, and **Japanese (`日本語`)**.

---

## Free vs. Pro Edition

| Capability | **Free Tier** | **Founder's Lifetime Pro — $39** |
| :--- | :---: | :---: |
| **Price** | **$0 Free Trial** | **$39 One-Time** *(First 300 copies, then $59)* |
| **Simultaneous System Maintainers** | Up to **2 Systems** (Pair Mode) | Up to **12 Systems** (Full Ecosystem) |
| **Collaboration Turn Quota** | **20 Starter Turns**, then **5 Turns / Day** | ✅ **Unlimited Turns** |
| **Supported CLIs (`claude`, `gemini`, `codex`, `opencode`, `agy`)** | ✅ All Supported | ✅ All Supported |
| **Permanent System Maintainer Role Binding (`.agy-peer.json`)** | ✅ Included | ✅ Included |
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

## Quickstart (60 Seconds — No Python Required)

1. **Download** the standalone native binary (`18.8MB`) from [**GitHub Releases**](https://github.com/godqqq1706/peercrew/releases/latest).
2. **Assign 1 Permanent AI Maintainer per System Repo** *(ERP, Groupware, Android, UTM)* → Save `.agy-peer.json`, click **`Wire MCP`** → **`Launch CLI`** → **`Connect All`**.
3. **Request Any Maintenance Fix or Cross-System Feature** → Your AI maintainers negotiate specs, write code & firewall configs, and pass E2E integration tests automatically!

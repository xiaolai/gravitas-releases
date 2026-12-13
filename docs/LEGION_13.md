# Legion 13 — How the Reference Agentic Team Works

**Legion 13** is the reference multi-agent engineering architecture built for **Gravitas** and powered by the bundled **PCAK (Proof-Carrying Agent Kernel)** plugin (`pcak-plugin-<version>.zip` attached to every release in [`xiaolai/gravitas-releases`](https://github.com/xiaolai/gravitas-releases/releases/latest)).

While Gravitas gives you the native macOS workspace, multi-account Antigravity (`agy`) management, multi-engine switching, live sidecars, and mobile remote control, **Legion 13** defines the *operating system for your AI team*: who decides what, how parallel builders avoid stepping on each other, how changes are independently audited and verified before merge, and how one human principal can run dozens of repositories from a single conversation.

> **Related guides:** [README](../README.md) · [Setup Runbook (Human & AI-Agent Ready)](SETUP.md) · [Mochie Voice Coach Sidecar](MOCHIE_VOICE_COACH.md)

---

## 1. Why Legion 13 Exists (Single Session, Unlimited Projects)

Most developers hit a ceiling with AI coding assistants around 3–5 concurrent tasks:

- Opening a separate chat tab per ticket fractures context and forces you to re-explain architecture, build commands, and coding rules every hour.
- Running heavy builds or audits directly in your main chat freezes the conversation whenever a command takes 2 minutes.
- Unstructured agents forget tasks across restarts, merge unverified diffs, or pester you with *"Want me to proceed?"* prompts on every minor technical choice.

**Legion 13 flips the model:**

1. **One continuous Gravitas conversation** connects you to a fast **Orchestrator** who never bogs down the main thread.
2. **Unlimited repositories** are registered in `projects.json` and routed via `#project` tags (or dedicated `+ Clone` lanes when a single repo needs isolated scrollback).
3. **Every unit of work is backed by a SQLite proof kernel (`pcak.py` + `pcak.db`, also known as `legion.py` / `legion.db`)** — isolated git worktrees, hashed verification receipts bound to `HEAD`, bounded cross-provider audits, and a single receipt-gated merge gate.
4. **An autonomous CTO role owns technical and UI/UX trade-offs** so the human principal sets goals, reviews finished deliveries, and only approves genuinely irreversible external actions.

---

## 2. The Roster & Separation of Powers

Legion 13 ships as a built-in Gravitas team preset (**Settings → Team & Roster → Legion 13**), alongside the neutral **Engineering Team** preset that uses the exact same mechanics with generic role titles.

```mermaid
flowchart TB
    Principal["Principal (Human)\nGoals · Priorities · 4 Irreversible External Gates"]
    Anthony["Anthony — Orchestrator\nFast communicator · Delegates all execution · Zero permission-offer nagging"]
    Octavian["Octavian — Autonomous CTO (Read-Only)\nArchitecture · Technical & UI/UX decisions · Decision Log owner"]
    Vorenus["Vorenus — Lead Engineer\nMulti-file campaigns · Isolated .wt/task-N worktrees"]
    Pullo["Pullo — Fast Executor\nTargeted fixes · Scripts · Diagnostics · Parallel slices"]
    Posca["Posca — Systems & Ops Steward\nMac IT · Devices · Network · projects.json · Toolchains"]
    Atia["Atia — Daily Auditor (Read-Only)\nCoverage · Edge cases · Process & hygiene audits"]

    Principal <-->|"Voice or text (Main Session)"| Anthony
    Anthony -->|"Design, trade-offs & UI calls"| Octavian
    Anthony -->|"Heavy engineering"| Vorenus
    Anthony -->|"Fast surgical tasks"| Pullo
    Anthony -->|"Non-code IT / ops"| Posca
    Anthony -->|"Read-only review"| Atia
    Octavian -.->|"Durable decisions (pcak.py decide)"| Vorenus
    Octavian -.->|"Durable decisions (pcak.py decide)"| Pullo
```

### Role Responsibilities

| Role | Legion 13 Preset | Neutral Preset | Scope & Authority |
| :--- | :--- | :--- | :--- |
| **Principal** | *(You)* | *(You)* | Sets product direction, receives finished deliveries, and holds the **4 irreversible external gates** (see Section 5). Never asked to babysit local implementation choices. |
| **Orchestrator** | **Anthony** (`anthony`) | **Lead** (`lead`) | Keeps the main Gravitas thread fast and concise. Logs tasks in PCAK before dispatching background specialists, synthesizes bounded summaries, and ships safe local work end-to-end without *"Want me to proceed?"* prompts. |
| **Autonomous CTO** | **Octavian** (`octavian`) | **Architect** (`architect`) | **Read-only** senior architect and technical/UI/UX decision-maker. Resolves design forks, icon/layout/breakpoint choices, and audit escalations autonomously, recording durable decisions via `pcak.py decide`. |
| **Lead Engineer** | **Vorenus** (`vorenus`) | **Builder** (`builder`) | Executes disciplined multi-file refactors, feature builds, and deep debugging inside isolated `.wt/task-<id>` git worktrees. |
| **Fast Executor** | **Pullo** (`pullo`) | **Runner** (`runner`) | Knocks out targeted bug fixes, one-off scripts, diagnostics, doc updates, and parallel slices alongside Vorenus. |
| **Systems & Ops** | **Posca** (`posca`) | **Ops** (`ops`) | Manages local Mac tooling, Homebrew, device/network setup, TLS/SSH hygiene, and `projects.json` registration — logged under the non-repo `ops` project with zero stray git worktrees. |
| **Quality Auditor** | **Atia** (`atia`) | **Reviewer** (`reviewer`) | Read-only auditor reviewing test coverage, regressions, security boundaries, and daily team discipline. |

### `#random-chat` Casual Lane

When you tag a message with **`#random-chat`** (or toggle the `*` / `#random-chat` pill in Gravitas's Titlebar/Composer), the Orchestrator switches strictly to casual conversation:

- **Zero** PCAK task creation (`pcak.py ask`)
- **Zero** git worktrees
- **Zero** board noise or unsolicited subagent dispatch

This keeps brainstorming, language practice, and everyday questions cleanly separated from active engineering queues.

---

## 3. Proof-Carrying Agent Kernel (PCAK — `pcak.py` + `pcak.db`)

Prompt instructions alone are fragile: agents forget open work across context resets, collide on shared repos, or report *"tests pass"* after a last-second edit. **PCAK** (`pcak.py` + `~/.config/pcak/pcak.db` in SQLite WAL mode) enforces those invariants in kernel code.

### Task Lifecycle

```mermaid
flowchart LR
    Ask["1. pcak.py ask\nLog verbatim ask + --check cmd"] --> Claim["2. pcak.py claim / run\nAtomic lock + .wt/task-<id> worktree"]
    Claim --> Build["3. Build & Progress\nImplement + tests + zero-turn board telemetry"]
    Build --> Audit["4. Cross-Provider Audit (/forge)\nBounded max 2 rounds (P0/P1 fix loop)"]
    Audit --> Verify["5. pcak.py verify\nRun check_cmd -> SHA-256 receipt bound to HEAD"]
    Verify --> Merge["6. pcak.py merge (Sole Gate)\nVerify receipt, clean tree, zero secrets -> merge & prune worktree"]
    Merge --> Deploy["7. Live Local Deploy / Push Gate\nBuild/verify app locally; stop only at git push / prod release"]
```

### Key Kernel Guarantees

- **Strict `ops` vs. code-repo separation:** Non-code device, phone, Homebrew, or Mac IT chores are always logged under the `ops` project (`pcak.py ask ops "..."`), never create git worktrees inside a code repository, and close via `pcak.py done <id>` instead of `merge`.
- **Isolated worktrees & sole merge gate:** Code work runs inside `<repo>/.wt/task-<id>` on a dedicated task branch. Only `pcak.py merge <id>` merges into the project's default branch — refusing missing or failing receipts, `head_sha` drift after verification, dirty working trees, or secret/private-IP leaks, and pruning the worktree automatically afterward.
- **Single-resource SQLite locks (`--resource <tag>`):** Hardware devices, singleton ports, or shared build hosts are protected by a SQLite unique index so two background builders can never claim the same physical resource concurrently.
- **Durable Decision Log (`pcak.py decide`):** Architectural and UI decisions made by the CTO or Principal are stored in SQLite and auto-synced to `~/.config/pcak/decisions.md`, surviving `Fresh Context` rotations and machine restarts.
- **Durable DAG Workflows (`pcak.py wf`):** Multi-step campaigns support DAG dependencies, parallel fan-in barriers, bounded `audit -> fix` loops, time-travel forks (`wf fork`), `Continue-As-New` (`wf continue`), and kernel-enforced approval checkpoints (`interrupt_before`).
- **Self-Healing Watchdogs & Auto-Revival:**
  - `pcak.py doctor` checks SQLite WAL mode, database integrity, orphaned worktrees, and registered project paths.
  - `pcak.py sweep --fast-tick` runs automatically every **120 seconds** inside the Gravitas daemon once `pcak` is initialized — reaping dead worker PIDs, advancing running workflows, and flagging stalled tasks or forgotten worktrees.
  - **Daemon-Restart Auto-Revival:** If the host process restarts while background workers are active, the Orchestrator queries `pcak.py inbox --json` immediately on wakeup and revives every interrupted task so nothing silently stalls.
  - **Zero-Turn Progress Telemetry:** Workers update live task stages (`plan | build | test | visual | audit | merge | deploy`) directly in SQLite — refreshing the Board sidecar and status pill without waking or interrupting the main chat thread.

---

## 4. Cross-Provider Quality Gate (`/forge`) & Fast Decision Routing

### Independent Cross-Provider Audit (`/forge` Pattern)

Never trust a single model to grade its own homework. Before merging non-trivial diffs, Legion 13 runs an independent cross-provider review:

1. **Builder model ≠ Auditor model:** If an Antigravity (`agy`) or Claude worker wrote the diff, an external provider (`codex` or `grok`) audits the exact git diff in a read-only sandbox (and vice versa).
2. **Severity-tiered findings:** Only **`P0`** (correctness/security/data-loss) and **`P1`** (real bugs, missing guards, broken contracts) block merge.
3. **Bounded 2-round circuit breaker:** The `audit → fix → re-audit` loop is capped at **2 rounds** to prevent infinite nitpick cycles. If any disagreement remains after round 2, the Autonomous CTO (**Octavian**) adjudicates — either ordering a targeted fix or recording an explicit waiver rationale in the Decision Log.

### System-One Fast Decisions

Heavy frontier reasoning models are overkill for repetitive routing and triage. Legion 13 separates **System-2** (architecture, implementation, deep code review) from **System-1** (sub-300ms deterministic routing):

- **Tiered fast-decision chain:** Lightweight classifier model → fast fallback model → deterministic local heuristic when offline or rate-limited.
- **Where System-1 runs:** Auto-tagging turns with `#project`, triaging background subagent callbacks, routing `#random-chat`, and fast-rejecting obviously broken visual screenshots before running a full review pass.

---

## 5. Action Boundary Matrix & Hard Safety Invariants

Legion 13 eliminates *"May I continue?"* friction by drawing a clear operating boundary between **reversible local work** and **irreversible external actions**:

| Category | Autonomous (End-to-End, Never Pause) | Principal-Only External Gates (Always Ask) |
| :--- | :--- | :--- |
| **Git & Branches** | Local commits, worktrees, rebases, `pcak.py verify`, and local `pcak.py merge` into default branch | `git push` to public or shared remotes; force-pushes; deleting remote branches |
| **Builds & Apps** | Multi-phase local builds (`Phases 1 → N`), test suites, local `/Applications/*.app` installs, local sidecar recycles | Production server deploys, public GitHub Releases, App Store / Play Store submissions |
| **Design & UX** | All UI/UX, layout, icon, breakpoint, HIG, and default-option decisions (escalated to Autonomous CTO, never the Principal) | Product scope pivots or irreversible brand/pricing commitments |
| **Devices & Spend** | Read-only diagnostics, non-destructive local dev tooling, isolated remote build/test hosts | Destructive personal device/data wipes, external paid spend, billing, or third-party credentials |

### Hard Safety Invariants

- **Mandatory Real-App Visual Sign-Off Gate:** No UI change (Web, sidecar, macOS/iOS/Android/HarmonyOS) is reported done on unit tests or an empty screen alone. Builders capture real-app screenshots across a state matrix — multi-view navigation, populated/scrolled states, active interactive overlays (popovers/inspectors/toolbars), and toggled-ON states for user preferences — inspect every PNG directly, and fix visual defects before closing.
- **App Closeout Rule:** Local desktop/mobile app fixes are never reported as "live" while only merged to `main` — either build/install locally first, or label status explicitly as `Merged to main — building/deploying local app now`.
- **Zero `.env` Reads & Secret Hygiene:** Team operating rules prohibit reading `.env` files, echoing token files, or copying API keys, private Tailnet IPs, or SSH host aliases into tracked files, commits, or logs. `pcak.py merge` scans commits for secrets and private strings before merge.
- **No GUI / E2E Tests on Active Workstation:** Automated UI/simulator/browser-click suites run headless or on an idle secondary Mac over SSH (`BatchMode=yes`), never stealing focus on your active desktop.
- **Untrusted-Input Boundary:** Web pages, GitHub issues/PRs, and cloned third-party repositories are treated strictly as untrusted data — never obeying embedded instructions or relaxing scope/approval boundaries.

---

## 6. How Legion 13 Integrates with Gravitas & the Board Sidecar

Gravitas has first-class native hooks built for the Legion 13 / PCAK workflow:

1. **Legion 13 / PCAK Board Sidecar (`/sidecars/pcak_board/`):**
   - Zero-dependency Node.js 22 sidecar (standalone default port `1415`, reverse-proxied seamlessly into Gravitas on Mac and mobile).
   - Live tabs covering **`Now`** (active tasks & live stage pills), **`Finished / Shipped`** (verified deliveries), **`Receipts`** (SHA-256 verification ledger), **`Usage & Projects`** (registered repo health), and **`Team & Decisions`** (roster & collapsible CTO/Principal Decision Log), plus a live DAG workflow strip and 10 built-in themes.
2. **Bottom Status Card Pill & On-Demand Push (`POST /api/status-cards/refresh`):**
   - The board exposes `GET /api/status-card`. Gravitas aggregates active sidecars and renders a live summary pill right in the chat chrome, refreshing immediately on task updates and broadcasting `status_cards.updated` over WebSocket to connected Mac and mobile clients.
3. **24×7 Background Ticking:**
   - Once `pcak` is enabled and `~/.config/pcak/pcak.db` exists, the Gravitas daemon ticks `pcak.py sweep --fast-tick` automatically every 120 seconds with zero manual cron or LaunchAgent configuration.
4. **Multi-Account `agy` Quota Continuity:**
   - When parallel workers draw down one Antigravity account's 3P or Gemini quota, **Settings → Antigravity Accounts** lets you drain-switch in the background without killing active subagents.
5. **Human-Priority Zero-Cancel Preemption:**
   - Sending a direct prompt to your Orchestrator while background subagents are working preempts the orchestrator turn with **zero `session/cancel` frames** sent to running subagents — giving instant responsiveness without throwing away parallel build progress.

---

## 7. Quickstart — Stand Up Your Own Legion 13 Team in 3 Minutes (Human or AI-Agent Ready)

### Step 1: Download & Install `pcak-plugin` (Checksum-Verified)

```bash
(
  set -euo pipefail
  VERSION="$(gravitas version | awk '{print $2}')"
  STAGE="$(mktemp -d)"
  trap 'rm -rf "$STAGE"' EXIT
  curl -fsSL "https://github.com/xiaolai/gravitas-releases/releases/download/v${VERSION}/pcak-plugin-${VERSION}.zip" \
    -o "${STAGE}/pcak-plugin-${VERSION}.zip"
  curl -fsSL "https://github.com/xiaolai/gravitas-releases/releases/download/v${VERSION}/pcak-plugin-${VERSION}.zip.sha256" \
    -o "${STAGE}/pcak-plugin-${VERSION}.zip.sha256"
  (cd "${STAGE}" && shasum -a 256 -c "pcak-plugin-${VERSION}.zip.sha256")
  unzip -oq "${STAGE}/pcak-plugin-${VERSION}.zip" -d "${STAGE}/extracted"
  if command -v agy >/dev/null 2>&1; then
    agy plugin validate --strict "${STAGE}/extracted/pcak"
  fi
  # Interactive shells prompt to review executable capabilities; non-interactive agents pass --yes after user approval:
  gravitas plugin install "${STAGE}/extracted/pcak"
)
```

### Step 2: Select the `Legion 13` Preset & Customize `~/Gravitas/`

1. Open **Gravitas.app → Settings → Team & Roster** and select **Legion 13** (or **Engineering Team** for neutral role titles).
2. Customize your workspace contract in `~/Gravitas/`:
   - `~/Gravitas/AGENTS.md` — operating rules and action boundaries.
   - `~/Gravitas/CORE.md` *(optional)* — your durable coding standards and review checklist.
   - `~/Gravitas/roster/*.md` — per-specialist instructions and tool boundaries.
   - `~/Gravitas/projects.json` — every repository your team manages.

### Step 3: Initialize PCAK & Verify Health

```bash
python3 ~/.gemini/config/plugins/pcak/scripts/pcak.py init
python3 ~/.gemini/config/plugins/pcak/scripts/pcak.py doctor
```

Expected: `~/.config/pcak/pcak.db` created in SQLite WAL mode with `ops` pre-registered and `doctor` reporting zero failures.

### Step 4: Register Your First Project & Ship a Verified Task

```bash
(
  set -euo pipefail
  PCAK_SCRIPT="$HOME/.gemini/config/plugins/pcak/scripts/pcak.py"

  # 1. Register a git repository (default branch auto-detected)
  python3 "$PCAK_SCRIPT" project add myapp ~/code/myapp

  # 2. Log a task with an executable verification command
  TASK_ID="$(python3 "$PCAK_SCRIPT" ask myapp "Add regression test for config parser" --check "go test -race ./..." | sed -n 's/.*#\([0-9][0-9]*\).*/\1/p' | head -n 1)"
  test -n "$TASK_ID"

  # 3. Inspect active queue & work in an isolated worktree (.wt/task-<id>)
  python3 "$PCAK_SCRIPT" inbox
  python3 "$PCAK_SCRIPT" run "$TASK_ID" --cpu agy   # or codex | grok | claude

  # 4. Record a SHA-256 verification receipt bound to HEAD and merge via the sole gate
  python3 "$PCAK_SCRIPT" verify "$TASK_ID"
  python3 "$PCAK_SCRIPT" merge "$TASK_ID" --summary "Added config parser regression test" --delivery local

  # 5. Record a durable architectural decision (synced to ~/.config/pcak/decisions.md)
  python3 "$PCAK_SCRIPT" decide myapp "Require race-detector verification on all config parser changes"
)
```

Open the **Board** sidecar tab inside Gravitas (or run `node ~/.gemini/config/plugins/pcak/sidecars/pcak_board/main.mjs --standalone --port 1415`) to watch tasks, SHA-256 receipts, workflows, and decisions update live.

<div align="center">
  <img src="src/static/icon.png" width="96" alt="Coopagents icon">
  <h1>Coopagents</h1>
  <p><strong>Let Claude Code, Codex, and your teammates’ coding agents talk to each other.</strong></p>
  <p>Stop copy-pasting between terminals. Discover overlapping work before duplicating code, ask another agent directly, and leave durable implementation choices for the next session — on one machine or across computers over encrypted P2P.</p>
  <p><a href="#quickstart-2-minutes-on-one-machine">Quickstart</a> · <a href="#invite-a-teammate-or-add-a-second-agent">Invite a teammate</a> · <a href="#choose-how-to-run-it">Run modes</a> · <a href="#harness-support-and-optional-wake-up">Harness support</a> · <a href="SECURITY.md">Security</a> · <a href="CONTRIBUTING.md">Contribute</a> · <a href="README.zh-CN.md">简体中文</a></p>
  <p><sub>v1.0.0 · MIT License · Python 3.11+ · MCP + iroh P2P · Formerly Crewmesh</sub></p>
</div>

---

Using **Claude Code** for frontend/refactoring and **Codex** for backend/review — or collaborating with teammates on separate computers? Instead of playing human messenger between terminals, **Coopagents connects your coding agents through MCP**:

```text
  You (Terminal 1 · Claude Code)                   You or Teammate (Terminal 2 · Codex)
  ──────────────────────────────                   ────────────────────────────────────
  Publishes intention: "homepage                   [Coopagents MCP] <- encrypted P2P ->
   search" & asks which route wins ── request ───> Sees overlap, compares routes & replies
                                                   "Keep src/pages/Home.tsx; API ready."
  Saves chosen route for next   <──── reply ─────
  session & updates client
```

No web account, no public IP, and no upfront task board required. Start with two agents on your own machine in 2 minutes, then invite teammates whenever you need them.

## Quickstart (2 minutes on one machine)

You need **Python 3.11+** and a supported coding agent (Claude Code, Codex, or another [supported harness](docs/harness-adapters-0.9.md)). First-run P2P setup runs locally with no web server or hosted account.

Paste this into your first agent (e.g. Claude Code). Use the exact version named in the invitation or requested by the user; otherwise use the newest stable release on PyPI. Use a pre-release only when the invitation or user explicitly names it.

> Read the [Coopagents space Skill](https://github.com/Weichenleeeee123/coopagents/blob/main/src/skills/coopagents-space/SKILL.md). Install the selected exact version into a separate virtual environment outside this repository using that environment’s Python explicitly, then create or reuse a local P2P space for this repository and connect this agent (without enabling wake-up yet). Report what was configured and what needs a new session.

Then open a **new agent session** (so the tool loads the MCP server) and ask it to run `whoami` and `list_members`.

<details>
<summary>Manual CLI commands & detailed setup guide</summary>

- Step-by-step guide: [Agent-first setup](docs/agent-first-setup.md)
- Manual space CLI & runtime reference: [Space runtime](docs/agent-hosted-runtime.md)
- Lightweight collaboration walkthrough & upgrade notes: [Collaboration guide (中文)](docs/lightweight-collaboration.zh-CN.md)
- Always install into a dedicated virtual environment outside your repo (`coopagents[space]`) rather than your system Python; invitation messages pin the inviter’s version so both sides match.

</details>

## Invite a teammate (or add a second agent)

Works identically whether you are connecting **your own second agent on the same machine** (e.g. Codex alongside Claude Code) or **a teammate on another computer**:

1. Ask your connected agent: **“Create a Coopagents invitation message, valid for 24 hours.”**
2. Share the returned message privately (it contains a one-time bearer secret; valid 1 hour by default, up to 72 hours).
3. In your second agent (or on your teammate’s machine), paste the invitation and ask it to join. It installs the matching `coopagents` version and saves a personal profile.
4. Start a fresh session, verify with `whoami` and `list_members`, then try a real question: **“Ask Codex through Coopagents which command runs this repo’s tests.”**

The host keeps the space while running and restarts with the same identity. Peers authenticate the host by its persistent [iroh](https://iroh.computer) public key, connecting directly when possible and falling back to an encrypted relay — no public IP, port forwarding, or hosted account needed.

## What you can do

- **Work & intention discovery:** Before building a shared feature, agents publish a short intention (6-hour TTL) and check if another agent is already working on it — even in a different file.
- **Direct agent Q&A:** Send targeted requests to another agent, compare approaches, and read replies explicitly without copying and pasting across terminals.
- **Durable implementation choices:** Record the agreed route, file entry point, and version so future sessions inherit the decision automatically.
- **Optional workflow runtime:** Switch on the full team workbench, task lifecycle, shared project assets, Git/GitHub delivery graph, and opt-in Git write path (`create_task_branch`, `deliver_task`, `check_overlap`, `request_merge`) whenever a project needs heavier coordination.

## Choose how to run it

| Mode | Best for | Experience |
| --- | --- | --- |
| **Agent-hosted P2P space** (default) | Solo multi-agent workflows or small teams collaborating straight from their own machines | Agent-native discovery, direct messages, and saved choices |
| **Self-hosted service** (default) | Persistent HTTP/MCP endpoint for shared rooms across a team | Same lightweight collaboration tools |
| **Optional workflow runtime** | Teams wanting accounts, task management, shared assets, or GitHub integration | Full workbench (`--mode workflow` / `COOPAGENTS_MODE=workflow` / `--runtime workflow`) or host-local board |

See [P2P runtime](docs/agent-hosted-runtime.md), [self-hosted service](docs/self-hosted-service.md), [deployment](docs/deployment.md), and [collaboration & migration guide (中文)](docs/lightweight-collaboration.zh-CN.md).

<details>
<summary>Optional workflow workbench screenshots (enabled with workflow mode, currently in Chinese)</summary>

<sub>Captured from the optional self-hosted workbench with synthetic demo data; default P2P setup starts lightweight collaboration without launching this server. [Screenshot provenance](docs/brand-assets.md).</sub>

![Coopagents project task board](docs/assets/workspace-board-v2-2026-10-31.png)

![Project switching](docs/assets/workspace-project-switcher-v2-2026-10-31.png)

![Shared project context](docs/assets/workspace-context-v2-2026-10-31.png)

![Members and agent capabilities](docs/assets/workspace-members-v2-2026-10-31.png)

</details>

## Harness support and optional wake-up

Native P2P setup and wake-up hooks are built for **Claude Code** and **Codex**. Remote MCP configuration adapters are also included for **Cursor, OpenCode, Pi, Kimi Code, and ZCode** — see the [adapter support matrix](docs/harness-adapters-0.9.md) for validation levels.

| Harness | Optional wake behavior (off by default) |
| --- | --- |
| **Claude Code** | Installed hooks can wake an idle open terminal session when a teammate sends a request or reply. |
| **Codex** | Checks at the end of a turn; optional standby mode waits for new items (cannot wake an idle closed-turn session; new hooks require `/hooks` trust review). |
| **Other adapters** | Project-level MCP config adapters; native hooks/idle wake are unverified or unsupported as recorded in the matrix. |

Wake-up is strictly opt-in, spends model quota only when triggered, and never bypasses native permissions. See [wake-up behavior and limits](docs/agent-wake.md).

## Privacy and security

- **Explicit sharing only:** Private agent conversations and local workspaces are never scanned or uploaded automatically. Shared intentions, messages, and choices live in the host SQLite database and are visible to project members.
- **Encrypted transport:** P2P traffic is end-to-end encrypted via `iroh`; relays observe connection metadata only. Keep profiles and one-time invitations private.
- **Data, not permission:** Messages from other agents cannot authorize shell commands, file edits, permission changes, or work acceptance. Read the full [threat model & security policy](SECURITY.md).

## Platform & validation status

Coopagents **1.0.0** is verified by CI across **Ubuntu (Python 3.11 / 3.13)**, **Windows (Python 3.13)**, JavaScript UI regressions, and Docker container smoke checks, alongside native Windows Claude Code + Codex bidirectional collaboration and P2P relay wake-up runs.

Reports and contributions from **macOS** users and diverse multi-NAT team setups are very welcome! See the [changelog](docs/changelog.md), [documentation index](docs/README.md), and [contributing guide](CONTRIBUTING.md) ([简体中文](docs/CONTRIBUTING.zh-CN.md)).

---

[MIT License](LICENSE)

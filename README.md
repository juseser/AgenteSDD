<div align="center">

# Agente SDD — Multi-Harness Spec-Driven Development Installer

**Stop AI coding agents from hallucinating, breaking contracts, or drifting out of scope.**  
Install a complete **Spec-Driven Development (SDD)** methodology into any new or existing repository for **Cursor**, **Claude Code**, **OpenCode**, **Antigravity**, and **Gemini CLI**.

[![English](https://img.shields.io/badge/Lang-English-2563EB?style=for-the-badge)](README.md)
[![Español](https://img.shields.io/badge/Idioma-Español-0F766E?style=for-the-badge)](README.es.md)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey?style=for-the-badge)](LICENSE)

![Cursor](https://img.shields.io/badge/Cursor-000000?style=flat-square&logo=cursor&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)
![OpenCode](https://img.shields.io/badge/OpenCode-18181B?style=flat-square&logoColor=white)
![Antigravity](https://img.shields.io/badge/Antigravity-4285F4?style=flat-square&logo=google&logoColor=white)
![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![EARS Syntax](https://img.shields.io/badge/Requirements-EARS-7C3AED?style=flat-square)

</div>

---

## Why Agente SDD?

AI coding assistants are fast—until they edit files they shouldn't, skip tests, silently alter API contracts, or invent behavior you never asked for.

**Agente SDD** is not a product app; it is a **methodology factory**. It inspects your repository first, profiles your real stack and commands, preserves your existing rules and MCP servers, and generates a tailored, least-privilege **4-role SDD workflow**:

```mermaid
flowchart LR
    U["User Request"] --> C["Coordinator\n(Triage & Gates)"]
    C -->|"1. Spec"| P["Planner\n(specs/ only)"]
    P -->|"Draft spec.md\n(EARS)"| R1["Reviewer\n(Read-only)"]
    R1 -->|"Gate 1:\nUser Approval"| P2["Planner\n(plan.md + tasks.md)"]
    P2 -->|"Gate 2:\nUser Approval"| I["Implementer\n(1 Task, TDD)"]
    I -->|"Gate 3:\nLiteral Test Output"| R2["Reviewer\n(RF-by-RF + Blind Spots)"]
    R2 -->|"Verified Evidence"| D["Done & MEMORY.md"]
```

### Core Guarantees
- **Discover before writing:** reads `package.json`, lockfiles, tests, CI, deploy config, and existing harness/MCP files. Never guesses your stack.
- **Zero destructive overwrites:** on existing repos, inventories `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`, `specs/`, rules, skills, and MCP configs—and proposes a diff before touching anything.
- **Least-privilege roles:** `coordinator` orchestrates and stops at human gates; `planner` edits only `specs/`; `implementer` runs one TDD task at a time; `reviewer` is strictly read-only and audits blind spots & critical zones.
- **Standalone EARS Requirements Writer:** turns messy tickets, emails, or notes into atomic, testable EARS requirements (`WHEN / WHILE / IF... THEN... THE SYSTEM SHALL...`).

---

## Quick Start

### Mode 1 — Install SDD in a Repository

1. Clone this repository and open it in **Antigravity** (or copy `.agents/skills/sdd-installer/` to your harness).
2. Ask the agent:
   ```text
   Implement SDD for /path/to/your-repo in Cursor.
   ```
   *(Replace `Cursor` with `Claude Code`, `OpenCode`, `Antigravity`, or `Gemini CLI`.)*
3. Review the discovered `sdd-profile.yaml`, existing-file inventory, and proposed tree.
4. Approve. The installer generates the adapted kit, replaces every placeholder, and validates `git status`.

### Mode 2 — Write Atomic EARS Requirements

```text
Write this requirement in EARS: Users should get a discount code at checkout,
but expired codes must be rejected and never charge the card twice.
```

Output example:
```markdown
- **FR-01** — WHEN a customer submits a valid discount code at checkout, THE SYSTEM SHALL apply the discount to the order total before payment capture.
- **FR-02** — IF a customer submits an expired discount code, THEN THE SYSTEM SHALL reject the code and display an expiration message without modifying the order total.
```
Plus assumptions, open questions (max 5), linked edge cases, and acceptance criteria—without generating unwanted code or specs.

---

## What It Generates Per Harness

| Harness | Generated Configuration | Coordinator & Subagents |
|---|---|---|
| **Common (all)** | `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`, `specs/README.md` | Shared contract & memory |
| **Cursor** | `.cursor/rules/{000-constitucion,010-sdd}.mdc` | `/coordinator` skill (`disable-model-invocation: true`) + `/planner`, `/implementer`, `/reviewer` agents |
| **Claude Code** | `CLAUDE.md` (`@AGENTS.md`), `.claude/rules/*.md` (`paths:`) | `/coordinator` & `sdd` skills + `.claude/agents/*.md` with `tools`/`disallowedTools` |
| **OpenCode** | `.opencode/skills/sdd/SKILL.md` | `coordinator` (`mode: primary`) + `planner`/`implementer`/`reviewer` (`mode: subagent` + `permissions`) |
| **Antigravity** | `.agents/rules/*.md`, `.agents/skills/sdd/SKILL.md` | `.agents/agents/{coordinator,planner,implementer,reviewer}.md` |
| **Gemini CLI** | `GEMINI.md` (`@AGENTS.md`), `.gemini/skills/sdd/SKILL.md` | `/coordinator` command (`.gemini/commands/coordinator.toml`) + `@planner`, `@implementer`, `@reviewer` agents |

> Full reference guide (in Spanish): [INSTRUCTIVO.md](INSTRUCTIVO.md)  
> Real example output: [examples/001-discount-coupons/](examples/001-discount-coupons/spec.md) (`spec.md` in EARS + `plan.md` + `tasks.md`)

---

## What It Never Touches

- Product source code, tests, or database migrations.
- `.env*` files or secret values (only variable names are listed).
- Existing MCP configs (`.cursor/mcp.json`, `.mcp.json`, `.agents/mcp_config.json`, `.claude/settings*.json`).
- Mixing multiple harnesses in one run.

---

## Want Production Presets & Bonus Security Skills?

This open repository gives you the complete **SDD Core Engine** free for non-commercial use.

If you want to skip manual setup and get:
- **3 production-ready stack presets** (`Next.js + Prisma + Stripe`, `Node.js / Express + PostgreSQL`, `Python + FastAPI`)
- **Pre-Deploy Security & Regression Auditor** (`pre-deploy-auditor` skill)
- **Risk-Based PR & Contract Reviewer** (`pr-reviewer` skill)
- **Commercial License** for unlimited client & team projects + self-contained `.zip` packages

- **Get SDD Pro Pack (\$5+):** [Download on Gumroad](https://juseser.gumroad.com/l/sdd-pro-pack)
- **Individual AI Skills (Free & Paid):** [Browse on Agensi.io](https://www.agensi.io/creators/sebastian-serrano)
- **Want me to set up SDD directly on your repo?** [Book a setup on Fiverr](https://www.fiverr.com/s/7jKvP04) or contact `juseser@gmail.com`

---

## Repository Structure

```text
├── AGENTS.md                           # Installer rules
├── INSTRUCTIVO.md                      # Detailed usage guide (ES)
├── MEMORY.md                           # Installer decisions & status
├── LICENSE                             # CC BY-NC-SA 4.0
├── docs/constitution.md                # Installer principles
├── sdd-profile.example.yaml            # Profile schema example
├── .agents/
│   ├── rules/010-sdd-installer.md
│   └── skills/
│       ├── sdd-installer/SKILL.md
│       └── ears-writer/SKILL.md
├── knowledge/                          # Method, EARS rubric, harnesses, discovery, validation
└── templates/                          # common, cursor, claude-code, opencode, antigravity, gemini-cli
```

---

## License

Licensed under [CC BY-NC-SA 4.0](LICENSE) — free to use and share with attribution for non-commercial purposes. Commercial redistribution or resale of this kit is prohibited without written permission.

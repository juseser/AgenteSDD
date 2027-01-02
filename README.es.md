<div align="center">

# Agente SDD — Instalador Multi-Harness de Spec-Driven Development

**Evita que los agentes de IA inventen requisitos, rompan contratos o se salgan de alcance.**  
Instala una metodología completa de **Spec-Driven Development (SDD)** en proyectos nuevos o existentes para **Cursor**, **Claude Code**, **OpenCode**, **Antigravity** y **Gemini CLI**.

[![English](https://img.shields.io/badge/Lang-English-2563EB?style=for-the-badge)](README.md)
[![Español](https://img.shields.io/badge/Idioma-Español-0F766E?style=for-the-badge)](README.es.md)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey?style=for-the-badge)](LICENSE)

![Cursor](https://img.shields.io/badge/Cursor-000000?style=flat-square&logo=cursor&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)
![OpenCode](https://img.shields.io/badge/OpenCode-18181B?style=flat-square&logoColor=white)
![Antigravity](https://img.shields.io/badge/Antigravity-4285F4?style=flat-square&logo=google&logoColor=white)
![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![EARS Syntax](https://img.shields.io/badge/Requisitos-EARS-7C3AED?style=flat-square)

</div>

---

## ¿Qué es Agente SDD?

Este repositorio no es un producto de software: es la **fábrica de metodología**. Inspecciona primero tu repositorio objetivo, perfila el stack y los comandos reales, preserva tu configuración y MCP existentes, y genera un flujo **SDD de 4 roles con principio de mínimo privilegio**:

```mermaid
flowchart LR
    U["Petición"] --> C["Coordinator\n(Triage y Puertas)"]
    C -->|"1. Spec"| P["Planner\n(solo specs/)"]
    P -->|"Borrador spec.md\n(EARS)"| R1["Reviewer\n(Solo lectura)"]
    R1 -->|"Puerta 1:\nAprobación humana"| P2["Planner\n(plan.md + tasks.md)"]
    P2 -->|"Puerta 2:\nAprobación humana"| I["Implementer\n(1 tarea, TDD)"]
    I -->|"Puerta 3:\nSalida literal de tests"| R2["Reviewer\n(RF por RF + Puntos ciegos)"]
    R2 -->|"Evidencia verificable"| D["Cierre y MEMORY.md"]
```

### Garantías principales
- **Descubre antes de escribir:** lee `package.json`, lockfiles, tests, CI, despliegue y configuración previa del harness/MCP. Nunca adivina tu stack.
- **Cero sobrescrituras destructivas:** en repos existentes inventaría `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`, `specs/`, reglas, skills y MCP, y propone merge con diff antes de escribir.
- **Roles separados:** `coordinator` coordina y para en puertas humanas; `planner` solo toca `specs/`; `implementer` ejecuta una tarea TDD por sesión; `reviewer` es solo lectura y audita puntos ciegos y zonas críticas.
- **Redactor EARS independiente (`ears-writer`):** convierte prosa, tickets o correos en requisitos atómicos y verificables en formato EARS.

---

## Inicio rápido

### Modo 1 — Instalar el kit SDD en un repo

1. Clona este repositorio y ábrelo en **Antigravity** (o copia `.agents/skills/sdd-installer/` a tu harness).
2. Pide:
   ```text
   Implementa SDD para /ruta/de/tu-repo en Cursor.
   ```
   *(Puedes usar `Cursor`, `Claude Code`, `OpenCode`, `Antigravity` o `Gemini CLI`.)*
3. Revisa el `sdd-profile.yaml`, el inventario de lo existente y el árbol propuesto.
4. Aprueba. El instalador adapta las plantillas, sustituye todos los placeholders y valida `git status`.

### Modo 2 — Redactar requisitos en EARS

```text
Redacta este requerimiento en EARS: Los usuarios pueden usar cupones en el checkout,
pero si el cupón expiró debe rechazarse sin cobrar la tarjeta.
```

Devuelve los RF en EARS, supuestos, preguntas abiertas (máx. 5), casos límite enlazados y criterios de aceptación, sin tocar código ni crear specs.

---

## Qué genera por harness

| Harness | Configuración generada | Coordinator y subagentes |
|---|---|---|
| **Común (todos)** | `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`, `specs/README.md` | Contrato y memoria compartida |
| **Cursor** | `.cursor/rules/{000-constitucion,010-sdd}.mdc` | Skill `/coordinator` (`disable-model-invocation: true`) + subagentes `/planner`, `/implementer`, `/reviewer` |
| **Claude Code** | `CLAUDE.md` (`@AGENTS.md`), `.claude/rules/*.md` (`paths:`) | Skills `/coordinator` y `sdd` + `.claude/agents/*.md` con `tools`/`disallowedTools` |
| **OpenCode** | `.opencode/skills/sdd/SKILL.md` | `coordinator` (`mode: primary`) + `planner`/`implementer`/`reviewer` (`mode: subagent` + `permissions`) |
| **Antigravity** | `.agents/rules/*.md`, `.agents/skills/sdd/SKILL.md` | `.agents/agents/{coordinator,planner,implementer,reviewer}.md` |
| **Gemini CLI** | `GEMINI.md` (`@AGENTS.md`), `.gemini/skills/sdd/SKILL.md` | Comando `/coordinator` (`.gemini/commands/coordinator.toml`) + subagentes `@planner`, `@implementer`, `@reviewer` |

> Guía completa paso a paso: [INSTRUCTIVO.md](INSTRUCTIVO.md)  
> Ejemplo real completo: [examples/001-discount-coupons/](examples/001-discount-coupons/spec.md) (`spec.md` en EARS + `plan.md` + `tasks.md`)

---

## Qué nunca toca

- Código de producto, tests ni migraciones de base de datos.
- Archivos `.env*` ni valores de secretos (solo lista nombres de variables).
- Configuración MCP existente (`.cursor/mcp.json`, `.mcp.json`, `.agents/mcp_config.json`, `.claude/settings*.json`).
- No mezcla harnesses en una misma ejecución.

---

## ¿Buscas presets listos para producción y skills extra de auditoría?

Este repositorio abierto incluye el **Core SDD** gratuito para uso no comercial.

Si quieres ahorrar tiempo con:
- **3 presets listos para producción** (`Next.js + Prisma + Stripe`, `Node.js / Express + PostgreSQL`, `Python + FastAPI`)
- **Auditor de seguridad y regresiones pre-deploy** (`pre-deploy-auditor`)
- **Revisor de PRs por riesgo y contratos** (`pr-reviewer`)
- **Licencia comercial** para proyectos ilimitados de clientes y equipos

- **Consigue SDD Pro Pack (\$5+):** [Descargar en Gumroad](https://juseser.gumroad.com/l/sdd-pro-pack)
- **Skills individuales (gratis y de pago):** [Ver tienda en Agensi.io](https://www.agensi.io/creators/sebastian-serrano)
- **¿Quieres que instale y adapte SDD directamente en tu repo?** [Solicítalo en Fiverr](https://www.fiverr.com/s/7jKvP04) o escribe a `juseser@gmail.com`

---

## Licencia

Distribuido bajo [CC BY-NC-SA 4.0](LICENSE) — uso y compartición gratuitos con atribución para fines no comerciales. Prohibida la redistribución o reventa comercial del kit sin autorización escrita.

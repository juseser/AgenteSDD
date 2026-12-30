# Agente SDD — instalador de metodología

> Instructivo completo: [INSTRUCTIVO.md](INSTRUCTIVO.md).

Este repo no es el producto: es la **fábrica**. Hace dos cosas:

1. Instala el kit SDD en proyectos **nuevos o existentes** para **Cursor**, **OpenCode**,
   **Antigravity** o **Claude Code**, preservando lo que ya haya.
2. Redacta requerimientos en **EARS** cuando le pasas una petición en prosa, un ticket o una
   nota.

## Uso: instalar el kit

1. Abre esta carpeta en Antigravity.
2. Pide: «Implementa SDD para `D:\ruta\repo` en Cursor» (o OpenCode/Antigravity/Claude Code).
3. El agente detecta el harness, inventaría lo existente, enseña `sdd-profile.yaml` y espera tu
   aprobación.
4. Genera `AGENTS.md`, `docs/constitution.md`, reglas, agentes/skills y `specs/README.md`.
   **No crea specs**: las pasas tú una a una.
5. Valida y te dice cómo invocar el coordinator en ese harness.

## Proyectos nuevos ya inicializados

El caso normal es un repo ya inicializado (`package.json` + dependencias). El instalador **lee
el stack de ahí**, no te lo pregunta. Tú solo le das la idea general del software.

No genera software ni specs: solo crea `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`, las
reglas/agentes/skills y `specs/README.md`. Las specs se las pasas tú una a una.

Si no hay `package.json`, entonces sí pregunta el stack (repo vacío de verdad).

## Uso: redactar EARS

```text
Redacta este requerimiento en EARS: <tu texto, ticket o nota>.
```

Devuelve los RF en EARS, supuestos, preguntas abiertas, casos límite y criterios de
aceptación. No crea spec ni toca código. Es independiente del planner; el planner consume los
RF cuando construye `spec.md`.

## Qué genera

- **Common:** `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`, `specs/README.md`.
- **Cursor:** `.cursor/rules/*.mdc`, `.cursor/agents/*.md`, `.cursor/skills/coordinator/SKILL.md`.
- **OpenCode:** `.opencode/agents/` (coordinator primary + planner/implementer/reviewer
  subagents) y `.opencode/skills/sdd/SKILL.md`.
- **Antigravity:** `.agents/rules/*.md`, `.agents/agents/*.md` y `.agents/skills/sdd/SKILL.md`.
- **Claude Code:** `CLAUDE.md` (importa `@AGENTS.md`), `.claude/rules/*.md`,
  `.claude/agents/*.md` y `.claude/skills/{coordinator,sdd}/SKILL.md`.

## Qué no hace

- No toca código, tests, migraciones, `.env*` ni secretos.
- No mezcla harnesses.
- No copia el kit de otro repo: adapta las plantillas al perfil.

## Estructura

```text
AGENTS.md
INSTRUCTIVO.md
README.md
MEMORY.md
docs/constitution.md
sdd-profile.example.yaml
.agents/rules/010-sdd-installer.md
.agents/skills/sdd-installer/SKILL.md
.agents/skills/ears-writer/SKILL.md
knowledge/{method,ears,harnesses,discovery,validation}.md
templates/common/*
templates/cursor/*
templates/opencode/*
templates/antigravity/*
templates/claude-code/*
```

## Regla de oro

El instalador **descubre antes de escribir**. Si no puede verificar un dato, pregunta. No
hereda supuestos de otro repo (Next, Vitest, build, etc.).

# MEMORY.md

## Estado actual
- Proyecto: instalador SDD para Cursor, OpenCode, Antigravity, Claude Code y Gemini CLI.
- Ejecuta desde Antigravity: `AGENTS.md` + `.agents/rules` + `.agents/skills/sdd-installer`.
- Incluye conocimiento común, módulo EARS, discovery/validation, auditoría de puntos ciegos,
  zonas críticas, cierre mínimo con evidencia y plantillas para los 5 harnesses.

## Decisiones
- Separar **método común** de **adaptadores**: el instalador no copia el kit de Cursor a
  OpenCode ni a Antigravity.
- El instalador descubre y perfila antes de generar; sin perfil no hay kit.
- Funciona sobre proyectos **nuevos o existentes**. En existentes inventaría y propone merge;
  no sobrescribe configuración ni duplica roles.
- En proyectos nuevos ya inicializados lee el stack de `package.json`; no lo pregunta. Pide solo
  la idea del software. No genera código ni specs: crea la metodología y `specs/README.md`; las
  specs las pasa el usuario una a una.
- EARS es una capacidad independiente (`ears-writer`). El planner lo consume porque la spec
  debe llevar EARS, pero no es el dueño. `knowledge/ears.md` tiene la rúbrica.
- Antigravity usa `.agents/agents`, `.agents/rules`, `.agents/skills` y `AGENTS.md`.
- OpenCode se modela con permisos declarativos: coordinator `mode: primary`, planner/implementer/reviewer
  `mode: subagent` con `permissions`.
- Cursor usa reglas `.mdc`, subagentes en `.cursor/agents` y coordinator como skill/modo; sin
  `.cursor/commands`.
- Claude Code usa `CLAUDE.md` (`@AGENTS.md`), `.claude/rules/*.md` (`paths:`), subagentes en
  `.claude/agents/*.md` con `tools`/`disallowedTools` y `skills: [sdd]`, y coordinator como
  skill `/coordinator` (`disable-model-invocation: true`). Preserva `.mcp.json` y
  `.claude/settings*.json`.
- Gemini CLI usa `GEMINI.md` (`@AGENTS.md`), custom command `.gemini/commands/coordinator.toml`
  (`/coordinator`), subagentes `.gemini/agents/*.md` (`@planner`, `@implementer`, `@reviewer`
  con `tools`) y skill `.gemini/skills/sdd/SKILL.md`. Preserva `.gemini/settings.json`.
- El `reviewer` en todos los harnesses ejecuta auditoría de puntos ciegos (auth/webhooks,
  fugas de credenciales/env, errores/race conditions, N+1/regresiones) y marca zonas críticas
  tocadas (`{{CRITICAL_ZONES}}`); el `coordinator` entrega cierre mínimo con evidencia (~5
  líneas) antes del «listo».

## Pendiente de verificar
- Merge en un repo existente: inventario, diff y no sobrescritura.
- EARS writer: que el agente lo invoque con `/ears-writer` o por descripción.
- Dry-run en Claude Code sobre `passvault` (`/coordinator`, subagentes `planner`/`implementer`/`reviewer`).

## Pendiente de verificar en Antigravity
- Nombres exactos de tools (`view_file`, `grep_search`, `replace_file_content`, `run_command`,
  `invoke_subagent`).
- Combinación exacta `mainAgent`/`subagent` para el coordinator.
- Ruta de `skills` en el frontmatter del subagente (`skills/sdd` vs `.agents/skills/sdd`).
- Invocación de subagentes desde el principal.

## Trampas
- No leer ni imprimir `.env*`; solo nombres de variables.
- No tocar código, tests, migraciones ni configuración existente de MCP.
- No dejar placeholders `{{...}}` en el kit generado.
- En pago por API, una spec sin tope de RF (p. ej. 72 RF) o lanzar `reviewer` por cada tarea
  dispara tokens y costo: tope duro de 10–15 RF por spec y 1 solo `reviewer` al final.

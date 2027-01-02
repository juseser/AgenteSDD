# Validation — comprobar el kit generado

## Común

- [ ] Existen `AGENTS.md`, `docs/constitution.md`, `MEMORY.md` y `specs/`.
- [ ] No queda ningún placeholder `{{...}}`.
- [ ] Los comandos del kit coinciden con el repo (`test`, `lint`, `format`, `build`, `start`).
- [ ] Los gates de despliegue son los reales (Vercel/Docker/ambos).
- [ ] `git status` del target solo muestra configuración nueva; no código tocado.
- [ ] No se leyeron, imprimieron ni copiaron secretos.
- [ ] La configuración previa de MCP/harness se preservó.
- [ ] Se preservaron `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`, `specs/`, reglas,
      agentes y skills existentes.
- [ ] Si hubo merge, el diff fue aprobado y no se duplicaron roles ni archivos.
- [ ] No se borraron specs ni configuración previa.
- [ ] Ninguna instrucción prohíbe `npm test`; los scripts live/manuales se nombran aparte.
- [ ] El perfil distingue `start` (local) de `start_prod` (producción) si difieren.
- [ ] En repos existentes no aparece la nota de scaffold.
- [ ] En Cursor y Claude Code, el coordinator tiene `disable-model-invocation: true` y los
      subagentes no delegan ni invocan a otros subagentes.
- [ ] El reviewer incluye auditoría de puntos ciegos (seguridad/auth/webhooks, fugas de
      credenciales/env en cliente, manejo de errores, race conditions/idempotencia,
      SQL/regresiones) y reporte de zonas críticas tocadas.
- [ ] El coordinator entrega cierre mínimo con evidencia (~5 líneas): archivos modificados,
      salida de gates, veredicto/auditoría del reviewer, zonas críticas tocadas y qué probar.

## Cursor

- [ ] `.cursor/rules/000-constitucion.mdc` y `010-sdd.mdc` tienen frontmatter válido.
- [ ] `.cursor/agents/{planner,implementer,reviewer}.md` existen y tienen `name`,
      `description` y `model`.
- [ ] `.cursor/skills/coordinator/SKILL.md` existe y tiene `name` y `description`.
- [ ] No se creó `.cursor/commands/` para los roles.
- [ ] El coordinator se invoca con `/coordinator`; los roles con `/planner`,
      `/implementer`, `/reviewer`.

## OpenCode

- [ ] `.opencode/agents/coordinator.md` tiene `mode: primary` y permisos coherentes.
- [ ] `.opencode/agents/{planner,implementer,reviewer}.md` tienen `mode: subagent`.
- [ ] Planner solo edita `specs/**`; reviewer no edita; implementer puede `shell`.
- [ ] `.opencode/skills/sdd/SKILL.md` existe.
- [ ] El coordinator invoca con `@planner`, `@implementer`, `@reviewer`.

## Antigravity

- [ ] `AGENTS.md` existe y es always-on.
- [ ] `.agents/rules/*.md` tienen `trigger` válido y `description`.
- [ ] `.agents/skills/sdd/SKILL.md` existe.
- [ ] `.agents/agents/coordinator.md` tiene `mainAgent: true` y `subagent: false`.
- [ ] Planner/implementer/reviewer tienen `subagent: true` y `mainAgent: false`.
- [ ] Los `tools` son nombres reales de tu versión; si no, el subagente puede colgarse.
- [ ] El principal puede invocar subagentes con `invoke_subagent`.
- [ ] Verificar en la app: el coordinator aparece como agente principal, el reviewer como
      subagente y la regla/skill se cargan.

## Claude Code

- [ ] `CLAUDE.md` existe e importa `@AGENTS.md` sin duplicarlo (o se hizo merge aprobado si
      ya existía).
- [ ] `.claude/rules/000-constitucion.md` (always-on, sin `paths:`) y
      `.claude/rules/010-sdd.md` (con `paths:` válidos) existen.
- [ ] `.claude/agents/{planner,implementer,reviewer}.md` existen y tienen `name`,
      `description`, `model`, `skills: [sdd]` y `tools`/`disallowedTools` coherentes.
- [ ] Planner bloquea `Bash` y `Agent`; implementer bloquea `Agent`; reviewer bloquea
      `Edit`, `Write`, `NotebookEdit` y `Agent`.
- [ ] `.claude/skills/coordinator/SKILL.md` existe con `disable-model-invocation: true`.
- [ ] `.claude/skills/sdd/SKILL.md` existe.
- [ ] `.mcp.json` y `.claude/settings*.json` previos se preservaron intactos.
- [ ] El coordinator se invoca con `/coordinator` en la sesión principal y delega en
      `planner`, `implementer` y `reviewer`.

## Gemini CLI

- [ ] `GEMINI.md` existe e importa `@AGENTS.md` sin duplicarlo (o se hizo merge aprobado si
      ya existía).
- [ ] `.gemini/commands/coordinator.toml` existe con `description`, `prompt` y `{{args}}`
      intacto (no sustituir `{{args}}`, es variable nativa de Gemini CLI).
- [ ] `.gemini/agents/{planner,implementer,reviewer}.md` existen con `name`, `description` y
      `tools` coherentes.
- [ ] Planner no tiene `run_shell_command`; reviewer no tiene `write_file` ni `replace`.
- [ ] `.gemini/skills/sdd/SKILL.md` existe.
- [ ] `.gemini/settings.json` previo (y `mcpServers`) se preservó intacto.
- [ ] El coordinator se invoca con `/coordinator` en la sesión principal y delega en
      `@planner`, `@implementer` y `@reviewer`.

## EARS (si el usuario pidió redactar requerimientos)

- [ ] Cada RF es atómico: un comportamiento por RF.
- [ ] Usa un patrón EARS (ubicuo, evento, estado, no deseado, opcional o complejo).
- [ ] El resultado es observable y verificable.
- [ ] No incluye implementación ni nombres de archivos/tablas.
- [ ] Los términos son consistentes.
- [ ] Hay casos límite y criterios de aceptación.
- [ ] Si faltaba información, hay supuestos y preguntas abiertas.
- [ ] No se creó spec, plan, tareas ni código si solo pidió EARS.

## Dry-run

1. Pide al coordinator que clasifique una petición de ejemplo: un typo (carril rápido) y una
   funcionalidad nueva (SDD).
2. Comprueba que no escribe código en el carril rápido sin aprobación.
3. Comprueba que en SDD delega en el planner y para en la puerta 1.
4. Comprueba que el planner produce un RF en EARS conforme a `knowledge/ears.md`.
5. Comprueba que el reviewer no edita, audita puntos ciegos (seguridad, fugas, errores, race
   conditions, regresiones) y reporta zonas críticas tocadas.
6. Comprueba que el coordinator entrega el cierre mínimo con evidencia (~5 líneas) al terminar.

## Informe final

Entrega: archivos creados, archivos preservados, checks ejecutados, pendientes de verificar y
cómo invocar el coordinator en ese harness.

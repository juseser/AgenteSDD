# Harnesses: Cursor, OpenCode, Antigravity, Claude Code y Gemini CLI

## Regla

El método es común; la implementación cambia. **No copies las plantillas de un harness a
otro.** Usa el adaptador correcto.

| Pieza | Cursor | OpenCode | Antigravity | Claude Code | Gemini CLI |
|---|---|---|---|---|---|
| Agente principal | Agent + `/coordinator` como skill/modo | `.opencode/agents/coordinator.md` con `mode: primary` | `.agents/agents/coordinator.md` con `mainAgent: true` | Sesión principal + `/coordinator` como skill (`disable-model-invocation: true`) | Sesión principal + `/coordinator` como custom command (`.gemini/commands/coordinator.toml`) |
| Subagentes | `.cursor/agents/*.md` | `.opencode/agents/*.md` con `mode: subagent` + `permissions` | `.agents/agents/*.md` con `subagent: true`, `tools`, `model` | `.claude/agents/*.md` con `tools`, `disallowedTools`, `skills`, `model` | `.gemini/agents/*.md` con `name`, `description`, `tools` (invocados con `@nombre`) |
| Reglas | `.cursor/rules/*.mdc` (`description`, `globs`, `alwaysApply`) | `AGENTS.md` + `docs/constitution.md` | `AGENTS.md` o `.agents/rules/*.md` (`trigger`) | `CLAUDE.md` (importa `@AGENTS.md`) + `.claude/rules/*.md` (`paths`) | `GEMINI.md` (importa `@AGENTS.md`) + `docs/constitution.md` |
| Skills | `.cursor/skills/*/SKILL.md` | `.opencode/skills/*/SKILL.md` | `.agents/skills/*/SKILL.md` | `.claude/skills/*/SKILL.md` | `.gemini/skills/*/SKILL.md` |
| MCP | `.cursor/mcp.json` | configuración de OpenCode | `.agents/mcp_config.json` o `~/.gemini/config/mcp_config.json` | `.mcp.json` (raíz o `.claude/.mcp.json`) y `.claude/settings.json` | `.gemini/settings.json` (`mcpServers`) |
| Permisos | `readonly` (tosco) + prompt | `permissions` en frontmatter (duros) | `tools` + sandbox + `commandExecutionPolicy` | `tools` / `disallowedTools` en subagentes + `.claude/settings.json` | `tools` en subagentes + Policy Engine (`.gemini/policy.toml` / `settings.json`) |

## Cursor

- Reglas: `.cursor/rules/<nombre>.mdc` con `description`, `globs`, `alwaysApply`.
- Subagentes: `.cursor/agents/<nombre>.md` con `name`, `description`, `model` y, opcional,
  `readonly` / `is_background`.
- Coordinator: **no** es un subagente. Es un skill usado como modo
  (`.cursor/skills/coordinator/SKILL.md`) o una regla always-on.
- Skill: `.cursor/skills/<nombre>/SKILL.md` con `name` y `description`; opcional `icon`,
  `color`.
- Sin `.cursor/commands`: los subagentes se invocan con `/planner`, `/implementer`,
  `/reviewer`.
- `readonly` puede bloquear build/test; no lo uses en el reviewer si necesita ejecutar.
- El coordinator skill debe llevar `disable-model-invocation: true` para que los subagentes no
  lo auto-invoquen; los prompts de subagente prohíben delegar.

## OpenCode

- Agentes: `.opencode/agents/<nombre>.md` con `description`, `mode: primary|subagent` y
  `permissions` (lista de `action`/`resource`/`effect`).
- Coordinator: `mode: primary`; permite `subagent` solo a planner/implementer/reviewer; niega
  `edit` y `shell` salvo comprobaciones concretas.
- Planner: `mode: subagent`; `edit` solo `specs/**`; sin `shell`, `webfetch` ni subagentes.
- Implementer: `mode: subagent`; `shell` permitido; sin `webfetch` ni subagentes.
- Reviewer: `mode: subagent`; sin `edit`; `shell` solo para tests/estado/diff.
- Skill: `.opencode/skills/sdd/SKILL.md` con el método, EARS y plantillas.
- El coordinator invoca con `@planner`, `@implementer`, `@reviewer`.

## Antigravity

- Reglas: `AGENTS.md` (always-on, sin frontmatter) o `.agents/rules/<nombre>.md` con
  `trigger: always_on | model_decision | glob | manual`, `description` y, si aplica, `globs`.
- Skills: `.agents/skills/<nombre>/SKILL.md` con `name` y `description`; global en
  `~/.gemini/config/skills/`.
- Subagentes: `.agents/agents/<nombre>.md` o `.agents/agents/<nombre>/agent.md` con
  `name`, `description`, `tools`, `mainAgent`, `subagent`, `model`,
  `commandExecutionPolicy`, `mcpServers`, `skills`.
- Coordinator: `mainAgent: true`, `subagent: false`; tools para leer, buscar e invocar
  subagentes.
- Planner/implementer/reviewer: `mainAgent: false`, `subagent: true`; el reviewer sin tools de
  edición.
- Invocación: el principal usa `invoke_subagent`.
- MCP: `.agents/mcp_config.json` (workspace) o `~/.gemini/config/mcp_config.json` (global).
- **Pendiente de verificar en tu versión:** nombres exactos de tools, combinación
  `mainAgent`/`subagent`, ruta de `skills` en el frontmatter e invocación por nombre. El
  instalador debe probar el kit mínimo antes de afirmar que funciona.

## Claude Code

- Instrucciones raíz: `CLAUDE.md` en la raíz del proyecto. Importa `@AGENTS.md` con la sintaxis
  `@` para mantener una sola fuente de verdad sin duplicar contenido.
- Reglas: `.claude/rules/<nombre>.md`. Sin frontmatter `paths:` se cargan siempre (always-on);
  con `paths:` (lista de globs) se cargan solo al tocar esos archivos.
- Subagentes: `.claude/agents/<nombre>.md` con `name`, `description`, `tools` y/o
  `disallowedTools`, `model: inherit` y `skills: [sdd]`.
  - **Planner:** `tools: [Read, Grep, Glob, Edit, Write]` y
    `disallowedTools: [Bash, WebFetch, WebSearch, Agent, NotebookEdit]`. Sin shell ni
    delegación; el prompt limita la edición a `specs/`.
  - **Implementer:** `disallowedTools: [Agent, WebFetch, WebSearch]`. Puede leer, editar y
    ejecutar `Bash` para tests/build/lint, pero no puede lanzar subagentes.
  - **Reviewer:** `tools: [Read, Grep, Glob, Bash]` y
    `disallowedTools: [Edit, Write, NotebookEdit, Agent, WebFetch, WebSearch]`. Solo lectura
    de archivos, ejecuta comprobaciones/diff y no puede editar ni delegar.
- Coordinator: **no** es un subagente. Es una skill usada como modo en la sesión principal
  (`.claude/skills/coordinator/SKILL.md`) con `disable-model-invocation: true`, invocada con
  `/coordinator`. Desde la sesión principal delega en `planner`, `implementer` y `reviewer`
  mediante la tool `Agent`.
- Skill compartida: `.claude/skills/sdd/SKILL.md` con método, EARS, auditoría y plantillas;
  precargada por los subagentes mediante `skills: [sdd]`.
- MCP y permisos del proyecto: `.mcp.json` (raíz) y `.claude/settings.json` /
  `.claude/settings.local.json`. Presérvalos siempre; nunca los sobrescribas sin diff.

## Gemini CLI

- Instrucciones raíz: `GEMINI.md` en la raíz del proyecto. Importa `@AGENTS.md` para mantener
  una sola fuente de verdad sin duplicar contenido.
- Coordinator: custom slash command en `.gemini/commands/coordinator.toml` (`description` +
  `prompt` usando `{{args}}`), invocado con `/coordinator` en la sesión principal.
- Subagentes: `.gemini/agents/<nombre>.md` con frontmatter YAML (`name`, `description`,
  `tools`), invocados con `@planner`, `@implementer` y `@reviewer`:
  - **Planner:** `tools: [read_file, read_many_files, list_directory, glob, search_file_content, write_file, replace]`. Sin `run_shell_command`; el prompt limita la edición a `specs/`.
  - **Implementer:** añade `run_shell_command` para ejecutar tests/lint/build; sin delegación.
  - **Reviewer:** `tools: [read_file, read_many_files, list_directory, glob, search_file_content, run_shell_command]` (estrictamente solo lectura: sin `write_file` ni `replace`).
- Skill compartida: `.gemini/skills/sdd/SKILL.md` con método, EARS, auditoría y plantillas.
- Configuración y MCP del proyecto: `.gemini/settings.json` (incluidos `mcpServers` y
  políticas). Presérvalo siempre; nunca lo sobrescribas sin diff.

## Capacidades que cambian el kit

- ¿Hay UI? Si no, no generes skills de diseño.
- ¿Hay build? Si no, no pongas `npm run build` como puerta.
- ¿Hay tests herméticos? Si no, el reviewer debe decirlo como bloqueo, no inventar verde.
- ¿Hay varios despliegues? El kit debe incluir los gates correspondientes.
- ¿Hay configuración previa del harness? Presérvala; no la sobrescribas sin diff.

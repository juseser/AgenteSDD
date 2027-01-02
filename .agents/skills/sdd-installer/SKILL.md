---
name: sdd-installer
description: Instala y adapta el kit SDD en un repositorio para Cursor, OpenCode, Antigravity, Claude Code o Gemini CLI. Úsala cuando el usuario pida implementar SDD en un proyecto.
---

# SDD Installer

## Cuándo se usa

Cuando el usuario diga «implementa SDD para este proyecto en
Cursor/OpenCode/Antigravity/Claude Code/Gemini CLI» o «instala la metodología SDD en este repo».

Si el usuario pide **redactar un requerimiento en EARS**, usa la skill `ears-writer` y para.
No crees spec, plan ni tareas salvo que también lo pida.

## Entradas

- `target_root`: ruta del repo objetivo (si no es el workspace, pídela).
- `harness`: `cursor`, `opencode`, `antigravity`, `claude-code` o `gemini-cli`.
- Si faltan, pregúntalas antes de tocar nada.

## Procedimiento

1. Lee `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`, `knowledge/method.md`,
   `knowledge/ears.md` y `knowledge/harnesses.md`.
2. Descubre con `knowledge/discovery.md`. No leas `.env*`; solo nombres de variables.
   Si hay `package.json`, lee el stack de ahí; no lo preguntes.
   Si el repo ya existe, inventaría `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`, `specs/`,
   reglas, agentes, skills y MCP existentes. No los sobrescribas.
   Si no hay `package.json`, pide el stack (repo vacío de verdad).
   En un proyecto nuevo ya inicializado, pide solo la idea general del software y marca
   `greenfield`.
   No generes código ni specs: el instalador solo crea la configuración SDD y
   `specs/README.md`.
3. Escribe `<target_root>/sdd-profile.yaml` con el perfil. Si el usuario no quiere el archivo
   en su repo, guárdalo en `profiles/<nombre>.yaml` de este instalador.
4. Enseña el perfil, el inventario de lo existente, la propuesta de merge y el árbol de
   archivos. **PARA** y espera aprobación.
5. Genera: `templates/common/*` + `templates/<harness>/*` en `<target_root>`. En
   `claude-code`, coloca `CLAUDE.md` en `<target_root>/CLAUDE.md` y el resto bajo
   `<target_root>/.claude/` (`rules/`, `agents/`, `skills/`). En `gemini-cli`, coloca
   `GEMINI.md` en `<target_root>/GEMINI.md` y el resto bajo `<target_root>/.gemini/`
   (`commands/`, `agents/`, `skills/`), preservando `{{args}}` en `coordinator.toml`.
6. Sustituye todos los placeholders (incluyendo `{{CRITICAL_ZONES}}` y, en `claude-code`,
   `{{SCOPE_GLOBS_YAML}}` como lista YAML indentada). Si `greenfield: true`, rellena
   `{{SCAFFOLD_NOTE}}` con la nota de scaffold; si el repo ya existe, déjala vacía. No debe
   quedar ningún `{{...}}`.
7. Valida con `knowledge/validation.md`; muestra `git status` del target.
8. Entrega: qué se creó, qué se preservó y cómo invocar el coordinator en ese harness.

## Reglas

- No escribas código de producto ni tests.
- No toques migraciones, `.env*`, secretos ni configuración existente de MCP.
- No mezcles harnesses ni copies el kit de otro repo.
- Si un dato no se puede verificar, pregunta; no inventes.
- Si el target está fuera del workspace y no hay permisos de escritura, pide abrirlo como
  workspace o copiar el kit generado.

## Referencias

- `knowledge/method.md` — método SDD y roles.
- `knowledge/ears.md` — patrones EARS y rúbrica.
- `.agents/skills/ears-writer/SKILL.md` — redacción independiente de requerimientos en EARS.
- `knowledge/harnesses.md` — rutas y frontmatter por harness.
- `knowledge/discovery.md` — qué inspeccionar.
- `knowledge/validation.md` — cómo comprobar el kit.
- `templates/common/`, `templates/cursor/`, `templates/opencode/`, `templates/antigravity/`,
  `templates/claude-code/`, `templates/gemini-cli/`.

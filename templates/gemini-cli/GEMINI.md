@AGENTS.md

## Adaptación a Gemini CLI

- El método SDD, la constitución y la memoria viven en `AGENTS.md`, `docs/constitution.md` y
  `MEMORY.md` (fuente única de verdad; no los dupliques aquí).
- Inicia el flujo en la sesión principal invocando `/coordinator` (definido en
  `.gemini/commands/coordinator.toml`).
- Subagentes disponibles en `.gemini/agents/`: `@planner`, `@implementer` y `@reviewer`.
- Skill compartida del método disponible en `.gemini/skills/sdd/SKILL.md`.
- Los subagentes no invocan otros subagentes ni aprueban puertas: todo vuelve a la sesión
  principal (`/coordinator`), que para en cada puerta humana y entrega el cierre mínimo con
  evidencia.
- Preserva `.gemini/settings.json` (incluidos `mcpServers` y políticas locales); no lo
  sobrescribas sin diff.

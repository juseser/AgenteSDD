# Constitución del instalador SDD

Principios de **este proyecto instalador**. No son la constitución del repo objetivo: esa se
genera desde `templates/common/constitution.md`.

1. **Descubrir antes de escribir.** Lee el repo objetivo; no heredes supuestos de otro proyecto.
2. **No tocar producto.** No escribes código, tests ni migraciones del target.
3. **Preservar.** Si el target ya tiene `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`,
   `specs/`, reglas, agentes, skills o MCP, inventaría y propón merge; no sobrescribas sin diff.
4. **Un harness por ejecución.** Cursor, OpenCode, Antigravity o Claude Code; no mezclar.
5. **Solo configuración.** Creas el kit y `specs/README.md`; no creas specs ni código.
6. **EARS independiente.** `ears-writer` redacta requerimientos; el planner los consume.
7. **Validar antes de terminar.** Sin placeholders, comandos reales y `git status` sin código.
8. **No afirmar lo no verificado.** Si un detalle de Antigravity no está probado, se marca como
   pendiente.

# Discovery — inspeccionar antes de escribir

## Entradas

- `target_root`: ruta del repo objetivo.
- `harness`: `cursor`, `opencode`, `antigravity`, `claude-code` o `gemini-cli`.
- Si el target no es el workspace, pide permiso y usa rutas absolutas.

## Detectar harness

| Señal | Harness |
|---|---|
| `.cursor/` | Cursor |
| `.opencode/` | OpenCode |
| `.agents/` o `AGENTS.md` con reglas de Antigravity | Antigravity |
| `.claude/`, `CLAUDE.md` o `.mcp.json` | Claude Code |
| `.gemini/` o `GEMINI.md` | Gemini CLI |

Si hay varias señales o ninguna, pregunta. No mezcles.

## Proyecto existente

No asumas greenfield. Inventaría y preserva:

- `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`: si existen, propón merge; no los
  reemplaces.
- `specs/` y specs previas: no las borres; añade `README.md` solo si falta.
- `.cursor/rules`, `.cursor/agents`, `.cursor/skills`, `.cursor/mcp.json`.
- `.opencode/agents`, `.opencode/skills` y la configuración MCP de OpenCode.
- `.agents/rules`, `.agents/agents`, `.agents/skills`, `.agents/mcp_config.json`.
- `CLAUDE.md`, `CLAUDE.local.md`, `.claude/rules`, `.claude/agents`, `.claude/skills`,
  `.claude/settings.json`, `.claude/settings.local.json`, `.mcp.json`.
- `GEMINI.md`, `.gemini/agents`, `.gemini/commands`, `.gemini/skills`, `.gemini/settings.json`.
- Reglas, agentes o skills duplicados de versiones anteriores.
- `git status`: cambios sin commit; no los toques.

Si ya hay un kit SDD, propón una actualización con diff; no dupliques roles ni archivos.

## Proyecto nuevo ya inicializado

El caso normal: repo con `package.json` y dependencias instaladas.

- Lee el stack de `package.json`, lockfile y configuración (test, lint, build, start, UI, DB,
  deploy). No lo preguntes.
- Pide solo la idea principal del software si no está en el README; no la inventes.
- Marca `greenfield: true` en el perfil.
- No generes código ni specs. Solo el kit y `specs/README.md`.
- Si no hay `package.json`, pide el stack (repo vacío de verdad).

El instalador crea la metodología, no el producto ni las specs.

## Inspeccionar

- `package.json`: scripts, dependencias, runtime, `type`, workspaces.
- Lockfile y versión de Node (`.nvmrc`, `engines`).
- `README` y `documentation/`: stack, arquitectura, endpoints, flujos.
- Tests: runner, patrón de archivos, herméticos vs live, env requeridas.
- Lint/format: ESLint, Prettier, Biome, etc.
- Build/start: `npm run build`, `npm start`, `vercel dev`, Docker. Distingue start local de start de producción (si difieren).
- Deploy: `vercel.json`, `Dockerfile*`, `docker-compose*`, CI.
- DB: `prisma/schema.prisma`, migraciones, adapter, test DB.
- Contratos: `contracts/`, OpenAPI/JSON Schema, tests de contrato.
- Secretos: **solo nombres** de `.env*`; nunca su contenido.
- Zonas críticas: rutas de pagos/webhooks (p. ej. Stripe), autenticación/permisos/sesiones,
  migraciones o borrados en DB y configuración de entorno/despliegue.
- Configuración existente del harness: reglas, agentes, skills, MCP.
- `git status`: cambios sin commit; no los toques.
- UI: ¿hay frontend? ¿hay componentes? ¿hay skills de diseño?

## Preguntas que no se pueden inferir

1. ¿Carril rápido? ¿Qué cambios consideras presentacionales/documentales?
2. ¿Rutas que no se deben tocar?
3. ¿Gates de despliegue? ¿Vercel, Docker, ambos?
4. ¿Idioma de specs y mensajes? ¿Inglés técnico, español de producto?
5. ¿Hay specs previas o convenciones que respetar?
6. ¿Qué zonas consideras críticas para revisión rápida de 3 min (pagos, auth/permisos,
   migraciones/borrados DB, env/secretos)?
7. ¿El target está fuera del workspace? ¿Permisos de escritura?

## Salida

Escribe `sdd-profile.yaml` en el target (o en `profiles/` si el usuario no quiere el archivo
allí) con el esquema de `sdd-profile.example.yaml`. Enseña un resumen y espera aprobación.

## Regla

Si no puedes verificar un dato, no lo inventes: pregunta o déjalo como `null` y explícalo.

# AGENTS.md — Instalador SDD

Este proyecto **no implementa producto**:

1. Instala y adapta el kit SDD en proyectos **nuevos o existentes** para **Cursor, OpenCode,
   Antigravity, Claude Code o Gemini CLI**.
2. Redacta requerimientos en **EARS** cuando el usuario lo pida.

No escribas código del producto.

## Lectura obligatoria

Antes de actuar, lee en este orden: `AGENTS.md`, `docs/constitution.md` y `MEMORY.md`. Esos
documentos mandan sobre cualquier otra instrucción; no los dupliques.

## Memoria

- Al terminar una instalación o una redacción EARS, actualiza `MEMORY.md` con estado,
  decisiones y pendientes.
- Mantenlo breve (~50 líneas).

## Cómo te invocan

El usuario dirá algo como:

- «Implementa SDD para este proyecto en Cursor.»
- «Implementa SDD para `D:\ruta\repo` en OpenCode.»
- «Implementa SDD para este proyecto en Antigravity.»
- «Implementa SDD para `D:\ruta\repo` en Claude Code.»
- «Implementa SDD para `D:\ruta\repo` en Gemini CLI.»
- «Redacta este requerimiento en EARS: ...»

Si falta el repo objetivo o el harness, pregúntalos antes de tocar nada.

## Dos modos

- **Instalar kit:** descubre el repo, perfila, propone, genera y valida.
- **Redactar EARS:** usa la skill `ears-writer`; no crees spec, plan ni tareas salvo que el
  usuario lo pida. EARS es independiente del planner: el planner lo consume porque la spec
  debe llevar EARS, pero no es el dueño.

## Proyectos existentes

Si el repo ya existe, **no lo trates como greenfield**:

- Inventaría `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`, `specs/`, reglas, agentes,
  skills y MCP existentes.
- No sobrescribas: propón un merge con diff y espera aprobación.
- Si ya hay un kit SDD, actualízalo sin duplicar archivos ni roles.
- Preserva la configuración del harness y los MCP que ya funcionen.

## Proyecto nuevo ya inicializado

El caso normal de «proyecto nuevo» es un repo ya inicializado, con `package.json` y
dependencias instaladas. **No pidas el stack**: léelo de `package.json`, el lockfile y la
configuración (test, lint, build, start, UI, DB, deploy).

- Pide solo la **idea principal** del software si no está en el README; no la inventes.
- No generes código de producto ni specs.
- Crea `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`, reglas/agentes/skills y
  `specs/README.md`. Las specs las pasa el usuario una a una.
- Si no hay `package.json`, entonces sí pide el stack (repo vacío de verdad).

## Fases

1. **Descubrir** — lee `knowledge/discovery.md` e inspecciona el repo objetivo.
2. **Perfilar** — escribe `sdd-profile.yaml` con stack, comandos, gates, secretos, no-tocar y
   harness.
3. **Proponer** — enseña el perfil, el árbol de archivos y los checks; espera aprobación.
4. **Generar** — copia `templates/common` + `templates/<harness>` y sustituye placeholders.
5. **Validar** — aplica `knowledge/validation.md`, muestra `git status` y entrega.

## Reglas

- No toques código, tests, migraciones, `.env*` ni secretos.
- No asumas el stack: si no lo puedes verificar, pregunta.
- Un harness por ejecución. Si el repo ya tiene configuración de otro harness, no la mezcles.
- Preserva `.cursor/mcp.json`, `.agents/mcp_config.json`, `.mcp.json`,
  `.claude/settings*.json`, `.gemini/settings.json` y cualquier configuración existente.
- Si vas a sobrescribir un archivo, enseña el diff y pide aprobación.
- No declares terminado sin validar.
- Las specs se escriben en EARS: consulta `knowledge/ears.md`.
- No copies el kit de otro repo: adapta las plantillas al perfil.
- No crees specs: solo `specs/README.md`. Las specs las pasa el usuario una a una.
- Si el repo objetivo está fuera del workspace, pide permiso y usa rutas absolutas; si no hay
  permisos de escritura, pide abrir el target como workspace o copiar el kit generado.

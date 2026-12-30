# Instructivo — Agente SDD

Este repo es una **fábrica de metodología**. No implementa producto: hace dos cosas.

1. **Instala el kit SDD** en un proyecto nuevo o existente, para **Cursor**, **OpenCode**,
   **Antigravity** o **Claude Code**, preservando lo que ya haya.
2. **Redacta requerimientos en EARS** cuando le pasas una petición en prosa, un ticket o una
   nota.

Se ejecuta desde **Antigravity**: abres esta carpeta y le pides lo que necesitas.

---

## 1. Cómo se ejecuta

1. Abre `D:\Programacion\Agente SDD` en Antigravity.
2. Escribe una petición como:

```text
Implementa SDD para D:\ruta\del\repo en Cursor.
```

o

```text
Redacta este requerimiento en EARS: <tu texto, ticket o nota>.
```

3. El agente lee `AGENTS.md`, las reglas de `.agents/rules/` y la skill que corresponda.
4. **No escribe nada hasta enseñarte el inventario, el perfil y el plan** (en el modo instalar).

---

## 2. Los dos modos

### Modo A — Instalar el kit SDD

Se usa cuando pides:

- «Implementa SDD para este proyecto en Cursor.»
- «Instala la metodología SDD en `D:\ruta\repo` para OpenCode.»
- «Adapta SDD a este repo para Antigravity.»
- «Implementa SDD para `D:\ruta\repo` en Claude Code.»

Qué hace:

1. Detecta o confirma el **harness**.
2. **Descubre** el repo objetivo.
3. Escribe un **perfil** (`sdd-profile.yaml`).
4. Enseña el perfil, el inventario y la propuesta de merge.
5. Espera tu aprobación.
6. Genera el kit desde las plantillas.
7. Valida y te dice cómo invocar el coordinator.

### Modo B — Redactar EARS

Se usa cuando pides:

- «Redacta este requerimiento en EARS: …»
- «Convierte este ticket a EARS.»
- «Revisa estos requisitos y pásalos a EARS.»

Qué hace:

- Separa el texto en RF atómicos.
- Aplica un patrón EARS.
- Devuelve supuestos, preguntas abiertas, casos límite y criterios de aceptación.
- **No crea spec, plan, tareas ni código** salvo que también lo pidas.

EARS es independiente del planner. El planner lo consume porque `spec.md` debe llevar EARS,
pero el dueño de la capacidad es la skill `ears-writer`.

### 2.1 Proyecto de 0 vs proyecto existente

- **Proyecto existente:** lee `package.json`, docs, tests, deploy y configuración; inventaría y
  propone merge. No sobrescribe.
- **Proyecto nuevo ya inicializado:** lee el stack de `package.json`, lockfile y configuración.
  No lo preguntes. Pide solo la idea principal del software.
- **Repo vacío de verdad (sin `package.json`):** pide el stack.
- **Regla:** el instalador crea la metodología, no la app ni las specs. `package.json` da stack
  y comandos; la idea la pones tú; las specs las pasas una a una.

---

## 3. Modo A: flujo detallado

### 3.1 Descubrir

El instalador lee `knowledge/discovery.md` e inspecciona:

- `package.json`, lockfile, runtime, módulo (CommonJS/ESM/TS).
- README y documentación.
- Tests: runner, archivos herméticos vs live.
- Lint, format, build y arranque.
- Despliegue: Vercel, Docker, CI.
- Base de datos: ORM, esquema, migraciones.
- Contratos: `contracts/`, OpenAPI, JSON Schema.
- Secretos: **solo nombres** de `.env*`; nunca su contenido.
- Configuración existente del harness y MCP.
- `git status`: cambios sin commit; no los toca.

### 3.2 Detección del harness

No lo adivina por lo que dices. Mira el repo:

| Señal | Harness |
|---|---|
| `.cursor/` | Cursor |
| `.opencode/` | OpenCode |
| `.agents/`, `GEMINI.md` o `AGENTS.md` de Antigravity | Antigravity |
| `.claude/`, `CLAUDE.md` o `.mcp.json` | Claude Code |

Si no hay señal o hay varias, **pregunta**. Un harness por ejecución; no mezcla.

### 3.3 Perfil

Escribe `sdd-profile.yaml` en el repo objetivo (o en `profiles/` del instalador si prefieres no
ensuciar el repo). Contiene:

- Proyecto, ruta y harness.
- Stack, módulo, framework, UI sí/no, ORM, DB.
- Comandos: test, lint, format, build, start.
- Tests herméticos y live.
- Despliegue y gates.
- Secretos, zonas críticas y rutas que no se tocan.
- Documentación y contratos.
- Configuración existente del harness/MCP.
- Idioma y alcance del carril rápido.
- Idioma de EARS.

Ejemplo completo en `sdd-profile.example.yaml`.

### 3.4 Proyecto existente

Si el repo ya existe, **no lo trata como greenfield**:

- Inventaría `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`, `specs/`, reglas, agentes,
  skills y MCP.
- Si algo existe, propone **merge con diff**; no lo reemplaza.
- Si ya hay un kit SDD, lo actualiza sin duplicar roles ni archivos.
- No borra specs previas.
- Preserva los MCP que ya funcionan.

### 3.5 Generar

Copia `templates/common/*` + `templates/<harness>/*` en el repo objetivo y sustituye los
placeholders. No debe quedar ningún `{{...}}`.

### 3.6 Validar

Aplica `knowledge/validation.md`:

- Archivos y frontmatter correctos.
- Comandos reales del repo.
- Gates de despliegue reales.
- Sin placeholders.
- Sin código tocado.
- `git status` solo con configuración nueva.
- Configuración existente preservada.
- Dry-run del coordinator: triage, EARS, reviewer sin editar.

### 3.7 Entregar

Te dice:

- Qué archivos creó.
- Qué preservó.
- Qué checks ejecutó.
- Qué quedó pendiente de verificar.
- Cómo invocar el coordinator en ese harness.

---

## 4. Qué genera por harness

### Common (todos)

| Archivo | Contenido |
|---|---|
| `AGENTS.md` | Stack, arquitectura, comandos, convenciones, reglas SDD, memoria y no-tocar |
| `docs/constitution.md` | Principios: contrato, tests, integraciones, datos, secretos, calidad, EARS, carril rápido, despliegue |
| `MEMORY.md` | Estado, decisiones y trampas |
| `specs/README.md` | Estructura de specs y reglas |

### Cursor

| Archivo | Contenido |
|---|---|
| `.cursor/rules/000-constitucion.mdc` | Regla always-on de arranque y paradas |
| `.cursor/rules/010-sdd.mdc` | Flujo, puertas, subagentes, comprobaciones |
| `.cursor/agents/planner.md` | Planner |
| `.cursor/agents/implementer.md` | Implementer |
| `.cursor/agents/reviewer.md` | Reviewer |
| `.cursor/skills/coordinator/SKILL.md` | Coordinator como skill/modo |

Sin `.cursor/commands`: los roles se invocan como `/planner`, `/implementer`, `/reviewer`.

### OpenCode

| Archivo | Contenido |
|---|---|
| `.opencode/agents/coordinator.md` | Coordinator `mode: primary` con permisos |
| `.opencode/agents/planner.md` | Planner `mode: subagent`, solo `specs/**` |
| `.opencode/agents/implementer.md` | Implementer `mode: subagent` |
| `.opencode/agents/reviewer.md` | Reviewer `mode: subagent`, sin edición |
| `.opencode/skills/sdd/SKILL.md` | Método, EARS y plantillas |

El coordinator invoca con `@planner`, `@implementer`, `@reviewer`.

### Antigravity

| Archivo | Contenido |
|---|---|
| `.agents/rules/000-constitucion.md` | `trigger: always_on` |
| `.agents/rules/010-sdd.md` | `trigger: glob` sobre specs y código |
| `.agents/agents/coordinator.md` | `mainAgent: true`, `subagent: false` |
| `.agents/agents/planner.md` | `subagent: true`, sin edición de código |
| `.agents/agents/implementer.md` | `subagent: true` |
| `.agents/agents/reviewer.md` | `subagent: true`, sin tools de edición |
| `.agents/skills/sdd/SKILL.md` | Método, EARS, auditoría y plantillas |

### Claude Code

| Archivo | Contenido |
|---|---|
| `CLAUDE.md` | Importa `@AGENTS.md` y enlaza `/coordinator` y los subagentes |
| `.claude/rules/000-constitucion.md` | Regla always-on de arranque, paradas y auditoría obligatoria |
| `.claude/rules/010-sdd.md` | Regla con `paths:` sobre specs y código, zonas críticas y cierre |
| `.claude/agents/planner.md` | Subagente planner (sin `Bash` ni `Agent`, `skills: [sdd]`) |
| `.claude/agents/implementer.md` | Subagente implementer (sin `Agent`, `skills: [sdd]`) |
| `.claude/agents/reviewer.md` | Subagente reviewer/auditor (solo lectura + `Bash`, sin `Edit`/`Write`/`Agent`) |
| `.claude/skills/coordinator/SKILL.md` | Coordinator como skill/modo (`/coordinator`, `disable-model-invocation: true`) |
| `.claude/skills/sdd/SKILL.md` | Método, EARS, auditoría de puntos ciegos y plantillas |

El coordinator se invoca con `/coordinator` en la sesión principal y delega en `planner`,
`implementer` y `reviewer`.

---

## 5. Modo B: EARS en detalle

### 5.1 Entrada

- Requerimiento en prosa.
- Ticket, correo o nota.
- Lista de deseos.
- Contexto del producto si existe.

### 5.2 Salida

```markdown
## Requisitos (EARS)
**RF-01** — CUANDO ..., EL SISTEMA DEBE ...

## Supuestos
- ...

## Preguntas abiertas
1. ...

## Casos límite
| Caso | Comportamiento | RF |

## Criterios de aceptación
- ...
```

### 5.3 Patrones

| Tipo | Plantilla |
|---|---|
| Ubicuo | `EL SISTEMA DEBE ...` |
| Evento | `CUANDO ..., EL SISTEMA DEBE ...` |
| Estado | `MIENTRAS ..., EL SISTEMA DEBE ...` |
| No deseado | `SI ..., ENTONCES EL SISTEMA DEBE ...` |
| Opcional | `DONDE ..., EL SISTEMA DEBE ...` |
| Complejo | `MIENTRAS ..., CUANDO ..., EL SISTEMA DEBE ...` |

### 5.4 Reglas

- Un RF, una respuesta.
- Verificable: sin «rápido», «bonito» o «fácil» sin criterio.
- Sin implementación: sin archivos, tablas, frameworks ni endpoints internos.
- Términos consistentes.
- Si falta información, pregunta antes de inventar.

### 5.5 Ejemplo

Entrada:

```text
Quiero que los usuarios puedan exportar sus gastos a CSV y que el archivo incluya fecha,
importe, pagador y participantes.
```

Salida:

```markdown
## Requisitos (EARS)
**RF-01** — CUANDO el operador solicita exportar los gastos de un grupo, EL SISTEMA DEBE
generar un archivo CSV con los gastos de ese grupo.
**RF-02** — EL SISTEMA DEBE incluir en cada fila la fecha, el importe, el pagador y los
participantes del gasto.
**RF-03** — SI el grupo no tiene gastos, ENTONCES EL SISTEMA DEBE generar un CSV con cabecera
y sin filas, o mostrar un mensaje claro; la decisión queda para la spec.
```

---

## 6. Estructura del repo

```text
D:\Programacion\Agente SDD\
├── AGENTS.md
├── INSTRUCTIVO.md
├── README.md
├── MEMORY.md
├── docs/constitution.md
├── sdd-profile.example.yaml
├── .agents/
│   ├── rules/010-sdd-installer.md
│   └── skills/
│       ├── sdd-installer/SKILL.md
│       └── ears-writer/SKILL.md
├── knowledge/
│   ├── method.md
│   ├── ears.md
│   ├── harnesses.md
│   ├── discovery.md
│   └── validation.md
└── templates/
    ├── common/
    ├── cursor/
    ├── opencode/
    ├── antigravity/
    └── claude-code/
```

---

## 7. Reglas de seguridad

- No se lee ni imprime `.env*`; solo nombres de variables.
- No se tocan secretos, tokens, JWT ni claves.
- No se toca código, tests ni migraciones.
- No se sobrescribe configuración existente sin diff y aprobación.
- No se mezclan harnesses.
- No se declara terminado sin validar.

---

## 8. Limitaciones y pendientes

- **Antigravity:** los nombres exactos de `tools` (`view_file`, `grep_search`,
  `replace_file_content`, `run_command`, `invoke_subagent`) y la combinación
  `mainAgent`/`subagent` deben verificarse en tu versión. La doc avisa de que un tool mal
  escrito puede colgar el subagente.
- **Antigravity:** la ruta de `skills` en el frontmatter (`skills/sdd` vs
  `.agents/skills/sdd`) debe probarse.
- **Target fuera del workspace:** si Antigravity no permite escribir fuera, hay que abrir el
  target como workspace o copiar el kit generado.
- **Merge:** en repos existentes, el instalador propone; no aplica cambios sin tu aprobación.

---

## 9. Prompts típicos

Sustituye `<...>` por tus datos.

### Proyecto nuevo ya inicializado

```text
Es un proyecto nuevo ya inicializado. Lee el stack de package.json, el lockfile y la
configuración; no me preguntes el stack. Idea: <qué es el software y para quién>.
Crea solo la configuración SDD para <Cursor|OpenCode|Antigravity|Claude Code>; no crees specs ni código.
```

### Proyecto existente

```text
Implementa SDD para <ruta> en <harness>. Es un proyecto existente: inventaría AGENTS.md,
docs/constitution.md, MEMORY.md, specs/, reglas, agentes, skills y MCP; propón merge con diff
y no sobrescribas nada sin mi aprobación.
```

### Solo EARS

```text
Redacta este requerimiento en EARS: <texto, ticket o nota>.
No crees spec, plan, tareas ni código.
```

### Primera spec después del kit

```text
Spec 001: <requerimiento>. Redáctala en EARS, muéstrame el borrador y para en la puerta 1.
```

### Revisar o actualizar un kit existente

```text
Revisa el kit SDD de <ruta> y actualízalo sin duplicar roles ni archivos. Enseña el diff.
```

### Repo vacío de verdad (sin `package.json`)

```text
Es un repo vacío, sin package.json. Pregúntame el stack antes de generar el kit. No crees
código; el scaffold será T1 de la primera spec que yo te pase.
```

---

## 10. Troubleshooting

| Síntoma | Qué hacer |
|---|---|
| No aparece `/sdd-installer` | Revisa `.agents/skills/sdd-installer/SKILL.md` y recarga |
| No aparece `/ears-writer` | Revisa `.agents/skills/ears-writer/SKILL.md` y recarga |
| No detecta el harness | Dilo explícitamente: Cursor, OpenCode, Antigravity o Claude Code |
| No puede escribir en el target | Abre el target como workspace o copia el kit |
| Un subagente de Antigravity se cuelga | Revisa los nombres de `tools` |
| El kit tiene `{{...}}` | El instalador no terminó de sustituir placeholders; pídele que valide |
| El repo ya tenía configuración | Pide el inventario y el diff antes de aprobar |

---

## 11. Glosario

- **SDD:** Spec-Driven Development. Spec → plan → tareas → implementación → validación.
- **RF:** requisito funcional numerado.
- **EARS:** plantilla para redactar requisitos atómicos y verificables.
- **Harness:** herramienta que ejecuta el agente: Cursor, OpenCode, Antigravity o Claude Code.
- **Coordinator:** reparte el trabajo y para en las puertas.
- **Planner:** escribe spec, plan y tareas.
- **Implementer:** ejecuta una tarea, tests primero.
- **Reviewer:** detecta y valida; no edita.
- **Puerta:** aprobación humana antes de avanzar.
- **Carril rápido:** cambio sin comportamiento/contrato/datos; se hace y se registra.
- **Perfil:** `sdd-profile.yaml` con los datos reales del repo objetivo.

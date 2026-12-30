# Specs

Cada spec es una rebanada vertical y vive en `specs/NNN-nombre/`:

```text
specs/NNN-nombre/
├── spec.md    # qué y porqué; RF en EARS, RNF, casos límite, fuera de alcance, criterios
├── plan.md    # cómo; contexto, contratos, archivos, tests, riesgos, desviaciones
└── tasks.md   # orden estricto; una tarea por sesión, con RF y «hecho cuando»
```

Reglas:

- `NNN` es el siguiente número libre (001, 002…).
- El planner escribe solo dentro de `specs/`; no toca código.
- No se escribe `plan.md` ni `tasks.md` hasta que la spec esté aprobada.
- Cada tarea se implementa en una sesión y se cierra con la salida literal de
  `{{TEST_COMMAND}}`.
- Los cambios que no tocan comportamiento, contrato, datos ni integración van por carril
  rápido y se registran en `spec.md`/`tasks.md` o en `MEMORY.md`.
- Un cambio de requisitos empieza por `spec.md` y enseña el diff antes de tocar plan, tareas
  o código.
- Si la tarea toca despliegue, incluye el gate que corresponda en `tasks.md`
  ({{DEPLOY_GATES}}).
{{SCAFFOLD_NOTE}}

Primera spec: invoca el coordinator del harness y pásale la petición.

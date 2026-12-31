# Método SDD

## Principio

La spec es el contrato: describe el **qué** y el **porqué** en requisitos numerados (RF). Si
algo no está en la spec, no se implementa; si falta un detalle, se para y se pregunta. El plan
decide el **cómo**. Las tareas dividen el plan en unidades de una sesión.

## Los cuatro roles

| Rol | Hace | No hace |
|---|---|---|
| **coordinator** | Reparte, pasa contexto, habla con el usuario, para en las puertas y entrega cierre con evidencia | Escribir, ejecutar, decidir por el usuario |
| **planner** | Escribe `spec.md`, `plan.md` y `tasks.md` | Tocar código |
| **implementer** | Ejecuta **una** tarea, tests primero | Rediseñar el plan, empezar la siguiente |
| **reviewer** | Detecta ambigüedades, RF sin cobertura, incumplimientos, vulnerabilidades/regresiones y zonas críticas tocadas | Arreglar, proponer soluciones, editar |

## Flujo

1. **Spec:** el planner redacta `spec.md`. Si falta contexto, devuelve preguntas.
2. **Clarificación:** el reviewer revisa la spec. Máximo 2 vueltas; a la segunda, triage y
   aprobación. La puerta es «ningún hallazgo que cambie comportamiento», no «cero hallazgos».
3. **Plan y tareas:** el planner escribe `plan.md` y `tasks.md` desde la spec aprobada.
4. **Implementación:** el implementer ejecuta **una** tarea. Tests primero (en rojo), después
   el código. Pega la salida literal y para.
5. **Validación y auditoría de puntos ciegos:** el reviewer (distinto al implementer) recorre
   RF por RF, ejecuta las comprobaciones y audita lo que las pruebas funcionales en pantalla no
   ven: seguridad/auth/permisos y firmas de webhooks, fugas de credenciales o variables privadas
   en cliente/logs, manejo de errores, condiciones de carrera/idempotencia, consultas lentas
   (N+1) y regresiones en módulos existentes. Además marca explícitamente si se tocaron **zonas
   críticas** (pagos, auth/permisos, migraciones o borrados en DB, env/secretos) con archivo y
   líneas para revisión humana dirigida de 3 minutos.
6. **Cierre con evidencia:** `Estado: completada`, criterios marcados o justificados, plan y
   código coincidentes (o desviaciones registradas), `MEMORY.md` al día y **resumen ejecutivo
   breve (~5 líneas)** del coordinator antes del «listo»: archivos modificados, resultado
   literal de build/lint/tests, veredicto de auditoría del reviewer, zonas críticas tocadas (o
   «ninguna») y qué validar funcionalmente.

## Puertas humanas

1. Spec aprobada.
2. Plan y tareas aprobados.
3. Tras cada tarea, salida literal en verde. Si hay rojo, para.
4. Máximo 2 vueltas de correcciones.

Un subagente no aprueba nada: su resultado vuelve al coordinator, que para en la puerta.

## Artefactos

- `specs/NNN-nombre/spec.md` — qué y porqué; RF en EARS, RNF, casos límite, fuera de alcance,
  criterios de finalización, decisiones delegadas al plan.
- `specs/NNN-nombre/plan.md` — contexto, modelo, contratos, archivos, decisiones, tests,
  riesgos, `## Desviaciones`, cobertura RF.
- `specs/NNN-nombre/tasks.md` — orden estricto; una tarea por sesión, con RF y «hecho cuando».
- `MEMORY.md` — estado, decisiones con su porqué y trampas; breve.

## Carril rápido

Solo para cambios que **no** alteran comportamiento, contrato, datos ni integración:
documentación, comentarios, formato o mensajes de log. Se implementan, se comprueban y se
registran en `spec.md`/`tasks.md` o en `MEMORY.md`. Si toca comportamiento o contrato, es
spec. Si dudas, especifica.

## Reglas de oro

- Una spec es una rebanada vertical concisa (**máximo 10–15 RF**), no el producto entero. Si
  pide más, se parte en 2 specs.
- El `reviewer` corre **una sola vez al final de la spec**, nunca tras cada tarea individual.
- Una tarea ≈ un commit revisable.
- No se ocultan desviaciones: se añaden a `## Desviaciones`.
- No se firma por el usuario la deuda visual: se marca y se agenda.
- No se copian prompts de otro repo sin adaptar comandos, stack y contratos.

# EARS — Easy Approach to Requirements Syntax

## Qué es

EARS es una plantilla para escribir requisitos atómicos y verificables. Cada RF tiene un
**disparador o estado** (si aplica), un **sujeto** y una **respuesta medible**. Se escribe en
presente y sin detalles de implementación.

## Patrones (español)

| Tipo | Plantilla | Cuándo |
|---|---|---|
| Ubicuo | `EL SISTEMA DEBE <respuesta>.` | Siempre, sin condición |
| Evento | `CUANDO <disparador>, EL SISTEMA DEBE <respuesta>.` | Reacción a un evento |
| Estado | `MIENTRAS <estado>, EL SISTEMA DEBE <respuesta>.` | Comportamiento durante un estado |
| No deseado | `SI <condición>, ENTONCES EL SISTEMA DEBE <respuesta>.` | Manejo de error o condición indeseada |
| Opcional | `DONDE <característica>, EL SISTEMA DEBE <respuesta>.` | Solo si existe una característica |
| Complejo | `MIENTRAS <estado>, CUANDO <disparador>, EL SISTEMA DEBE <respuesta>.` | Estado + evento |

En inglés: `THE SYSTEM SHALL...`, `WHEN...`, `WHILE...`, `IF... THEN...`, `WHERE...`.

## Reglas de redacción

1. **Un RF, una respuesta.** No encadenes dos comportamientos con «y».
2. **Verificable.** Nada de «rápido», «intenso», «bonito» o «fácil» sin criterio medible.
3. **Sin implementación.** No nombres de archivos, tablas, frameworks ni endpoints internos.
4. **Términos consistentes.** Si dices «participante», no alternes con «miembro» sin definirlo.
5. **Disparador explícito.** Si depende de un evento o estado, dilo.
6. **Resultado observable.** Qué ve, qué cambia o qué se persiste.
7. **Numeración estable.** `RF-01`, `RF-02`… No renumeres al añadir; añade al final.
8. **Caso límite enlazado.** Cada borde relevante apunta a su RF.

## Rúbrica del reviewer

- [ ] ¿Tiene sujeto y respuesta?
- [ ] ¿El disparador/estado está explícito?
- [ ] ¿Hay un solo «debe»?
- [ ] ¿Se puede comprobar con un test o una observación?
- [ ] ¿Evita adjetivos vagos?
- [ ] ¿Evita decisiones de implementación?
- [ ] ¿Usa los mismos términos que el resto de la spec?
- [ ] ¿Los casos límite están enlazados?

## Ejemplos

**Bien:**
- `RF-03 — CUANDO el operador guarda un gasto con importe válido, EL SISTEMA DEBE persistir el gasto y recalcular los saldos netos del grupo.`
- `RF-07 — SI el participante es pagador de un gasto, ENTONCES EL SISTEMA DEBE impedir su borrado y mostrar un mensaje en español.`

**Mal:**
- «El sistema debe ser rápido y fácil de usar.» (no verificable)
- «El sistema debe guardar en la tabla `expenses` con Prisma.» (implementación)
- «El sistema debe validar el gasto y actualizar la UI y los saldos.» (dos respuestas)

## Plantilla de spec

```markdown
# Spec NNN — <nombre>
Estado: borrador | aprobada | completada

## Objetivo
## Alcance
## Requisitos funcionales (EARS)
**RF-01** — CUANDO ..., EL SISTEMA DEBE ...
## Requisitos no funcionales
## Casos límite
| Caso | Comportamiento | RF |
## Fuera de alcance
## Criterios de finalización
## Decisiones delegadas al plan
```

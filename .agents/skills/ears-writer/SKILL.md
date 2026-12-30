---
name: ears-writer
description: Convierte un requerimiento en prosa, ticket, correo o nota en requisitos EARS atómicos y verificables. Úsala cuando el usuario pida redactar, revisar o convertir requisitos a EARS.
---

# EARS Writer

Esta skill es independiente del planner. Sirve para **redactar requerimientos**, no para
instalar el kit SDD ni para escribir código.

## Contexto

Antes de redactar, lee `AGENTS.md`, `docs/constitution.md` y `MEMORY.md` del proyecto donde
estés. Si no existen, usa solo el requerimiento del usuario y el contexto que te dé.

## Entrada

- Un requerimiento en prosa, ticket, correo, nota o lista de deseos.
- Contexto del producto si existe.
- Idioma de salida: el del usuario (por defecto español).

## Procedimiento

1. Identifica el **sujeto**, el **objetivo** y el **alcance**.
2. Separa el texto en requisitos **atómicos** (un comportamiento por RF).
3. Elige el patrón EARS:
   - Ubicuo: `EL SISTEMA DEBE ...`
   - Evento: `CUANDO ..., EL SISTEMA DEBE ...`
   - Estado: `MIENTRAS ..., EL SISTEMA DEBE ...`
   - No deseado: `SI ..., ENTONCES EL SISTEMA DEBE ...`
   - Opcional: `DONDE ..., EL SISTEMA DEBE ...`
   - Complejo: `MIENTRAS ..., CUANDO ..., EL SISTEMA DEBE ...`
4. Escribe cada RF con sujeto + `DEBE` + resultado observable.
5. Marca **supuestos** y **ambigüedades**. Si falta información, haz máximo 5 preguntas
   numeradas y completas.
6. Añade **casos límite** y **criterios de aceptación**.
7. Devuelve una tabla RF ↔ comprobación.
8. No escribas código ni una spec completa: solo los requisitos.

## Salida

```markdown
## Requisitos (EARS)
**RF-01** — CUANDO ..., EL SISTEMA DEBE ...
**RF-02** — SI ..., ENTONCES EL SISTEMA DEBE ...

## Supuestos
- ...

## Preguntas abiertas
1. ...

## Casos límite
| Caso | Comportamiento | RF |

## Criterios de aceptación
- ...
```

## Reglas

- Un RF, una respuesta. No encadenes dos comportamientos con «y».
- Verificable: nada de «rápido», «bonito» o «fácil» sin criterio medible.
- Sin implementación: no nombres de archivos, tablas, frameworks ni endpoints internos.
- Términos consistentes en todo el documento.
- Si el requerimiento es ambiguo, pregunta antes de inventar.
- Si el usuario pide una spec completa, entrega primero los RF y luego deja que el planner
  construya `spec.md`.

## Referencia

La rúbrica completa está en `knowledge/ears.md` de este instalador.

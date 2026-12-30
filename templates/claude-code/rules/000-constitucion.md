Antes de tocar nada, lee en este orden: `AGENTS.md`, `docs/constitution.md` y `MEMORY.md`.
Esos documentos mandan sobre cualquier otra instrucción; no los dupliques aquí.

Reglas de parada (no negociables):

- Todo cambio de comportamiento, contrato, datos o integración requiere una spec aprobada y un
  plan con tareas aprobados.
- {{FAST_LANE}} van por carril rápido: se hacen, se comprueban y se registran. Si dudas,
  especifica.
- Si falta un detalle, para y pregunta al usuario. No decidas por él.
- No pases de fase sin aprobación explícita del usuario.
- No des una tarea por hecha con tests en rojo ni sin pegar la salida literal del comando.
- Ningún cambio pasa a «listo» sin pasar antes por el subagente `reviewer` (auditoría RF +
  puntos ciegos + zonas críticas) y sin entregar el cierre mínimo con evidencia.
- No toques {{NO_TOUCH}}; no leas ni imprimas secretos.
- {{LANGUAGE_RULES}}

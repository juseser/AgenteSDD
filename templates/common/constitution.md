# Constitución de {{PROJECT_NAME}}

Principios innegociables. Toda spec, plan y tarea debe cumplirlos.

1. **Contrato primero:** {{CONTRACT_SCOPE}}. Cambiarlos requiere spec aprobada y una
   comprobación de contrato ({{CONTRACTS_PATHS}}).
2. **Tests herméticos:** `{{TEST_COMMAND}}` debe pasar sin red y sin tocar servicios reales.
   {{TEST_NOTES}}
3. **Integraciones como borde:** {{INTEGRATIONS}}. La lógica pura se prueba con fixtures;
   ninguna prueba automática debe escribir en servicios reales.
4. **Datos:** {{DATA_SOURCE}}. Las migraciones se generan con la herramienta del proyecto y no
   se editan a mano.
5. **Secretos:** {{SECRETS}}. No se leen, imprimen ni commitean.
6. **Separación:** {{ARCHITECTURE_LAYERS}}.
7. **Idioma:** {{LANGUAGE_RULES}}.
8. **Puertas de calidad:** {{QUALITY_GATES}}.
9. **Trazabilidad:** cada RF tiene una comprobación asociada. Nada implementado que no esté en
   la spec; nada en la spec sin evidencia al cerrar.
10. **Carril rápido:** {{FAST_LANE}}. Si toca comportamiento, contrato, datos o integración,
    es spec.
11. **Despliegue:** {{DEPLOY_GATES}}.

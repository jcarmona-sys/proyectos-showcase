# Ingeniería de software asistida por IA

OpenAI Codex y ChatGPT pueden apoyar el trabajo de ingeniería bajo supervisión humana. Esta auditoría y reconstrucción del portafolio utiliza Codex para inspeccionar evidencias, elaborar documentación y ejecutar validaciones locales. La experiencia de cada proyecto se limita a lo que sus evidencias permiten atribuir.

## Flujo de trabajo

1. **Requisitos y contexto.** Delimitar el problema, los criterios de aceptación y las restricciones de privacidad.
2. **Planeación y arquitectura.** Revisar el código existente, descomponer cambios y evaluar dependencias.
3. **Asistencia dirigida.** Formular instrucciones concretas para explorar, implementar o refactorizar cambios pequeños.
4. **Revisión.** Inspeccionar diferencias, contratos, permisos y posibles regresiones.
5. **Validación.** Ejecutar pruebas apropiadas en entornos aislados y registrar resultados y límites.
6. **Entrega.** Documentar decisiones y evidencias, revisar cambios con criterio humano y conservar el historial de Git.

## Alcances distintos

- El desarrollo asistido por IA describe el proceso de ingeniería y requiere revisión humana.
- Una aplicación con funciones de IA requiere evidencia de modelos o servicios implementados. Las capacidades de voz de Enrique se documentan según su implementación.
- Las automatizaciones de documentos, importaciones y reportes pueden funcionar con reglas convencionales. Su ejecución no implica el uso de modelos.

La salida generada se considera una propuesta hasta verificarla. Los datos sensibles y secretos deben mantenerse fuera de instrucciones y evidencias públicas.

[Calidad](quality-assurance.md) · [Seguridad](security.md)

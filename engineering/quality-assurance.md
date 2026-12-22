# Calidad y validación

La validación combina lectura de código, revisión de contratos, pruebas automatizadas existentes y comprobaciones reproducibles. El estado de cada prueba depende de su ejecución y del entorno.

## Evidencia de esta revisión

En JZ-inv se ejecutaron las comprobaciones locales de navegación y acceso al proyecto. Son pruebas estáticas de la aplicación y no acreditan una conexión a servicios remotos. Las capturas de demostración utilizan respuestas simuladas y datos sintéticos.

Para WOM, TCM, PCM y NOM-035 se revisaron archivos de pruebas y reportes disponibles. Los resultados históricos y las validaciones documentadas por el proyecto conservan su fecha y contexto originales. No se ejecutaron pruebas contra bases operativas ni se certificó una aceptación productiva.

## Criterios por tipo de prueba

| Tipo | Propósito |
|---|---|
| Unitaria | Reglas de dominio y transformaciones. |
| Funcional | Flujos de usuario y respuesta de la aplicación. |
| Integración | Contratos entre componentes en entornos aislados. |
| Autorización | Permisos, alcance por proyecto y acceso a recursos. |
| Regresión | Cambios de comportamiento y compatibilidad entre versiones. |
| Datos | Integridad, migraciones de prueba y transacciones en bases aisladas. |

[Seguridad](security.md) · [Validación del portafolio](../docs/validation.md)

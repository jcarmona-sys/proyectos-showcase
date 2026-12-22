# Arquitectura del ecosistema

La suite ITC reúne módulos con servicios de dominio, interfaz web y persistencia relacional. Existen aplicaciones independientes e implementaciones históricas con fronteras propias. Las relaciones se representan de forma conceptual y omiten topologías y datos internos.

![Ecosistema](../assets/diagrams/ecosistema.svg)

## Evolución

![Evolución](../assets/diagrams/evolucion.svg)

WOM conserva una línea histórica Python/Access y una implementación Laravel. PCM tiene una línea FastAPI/Jinja/SQLite, una aplicación de rendimientos y trabajo de integración Laravel. Las flechas discontinuas indican correspondencias parciales o evolución, sin implicar una migración completa de datos.

## Acceso y documentos

![Acceso y documentos](../assets/diagrams/seguridad.svg)

La identidad habilita la evaluación de permisos. Los servicios aplican reglas y alcance antes de consultar o emitir documentos. Los snapshots preservan los datos seleccionados para una versión cuando el flujo los implementa.

[Integraciones](integrations.md) · [Catálogo](../README.md)

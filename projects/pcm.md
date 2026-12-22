# PCM · Control de proyecto

**Tipo** Familia de módulos · **Estado** Implementaciones diferenciadas

## Descripción y problema

Centraliza actividades, avance, reportes diarios y seguimiento de contratos.

## Participación y alcance

Trabajo en control de obra y consolidación; componentes compartidos con el equipo de la suite.

## Tecnologías

PHP, Laravel, Livewire, Eloquent en integración; Python, FastAPI, Jinja2 y SQL en PCM 2.0.

## Arquitectura

La integración Laravel mantiene modelos de proyecto, avance, asistencia, contratos y reportes. PCM 2.0 independiente utiliza una API Python.

## Funcionalidades

- Actividades y avance diario
- Personal, asistencia y cuadrillas
- Contratos y estimaciones
- Reportes diarios y análisis
- Auditoría de cambios en la integración

## Integraciones

- Referencias a órdenes WOM y catálogos sujetas al contrato verificado
- La conciliación entre sistemas requiere identificadores estables

## Seguridad

En integración se aplican contexto de proyecto y políticas compartidas. La seguridad varía por implementación.

## Testing y calidad

Se localizaron servicios de consolidación y pruebas de integración; los resultados de entregas anteriores son históricos.

## Evolución técnica

El PCM heredado fue retirado en la línea independiente PCM 2.0. La línea Laravel se evalúa separadamente.

## Origen y alcance de la evidencia

Monorepo y referencias locales de integración.

## Evidencias visuales

Evidencia visual corporativa pendiente de autorización de divulgación. Se ofrece documentación conceptual sanitizada.

## Limitaciones

La aceptación y publicación de cada implementación requieren evidencias independientes.

## Enlaces públicos permitidos

[Catálogo](../README.md) · [Cobertura](../docs/portfolio-coverage.md) · [Calidad](../engineering/quality-assurance.md)

[Arquitectura conceptual](../architecture/ecosystem.md)

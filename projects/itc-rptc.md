# ITC-RPTc · Cableado y reportes

**Tipo** Aplicación web · **Estado** En evolución

## Descripción y problema

Relaciona cédulas de cableado y reportes de inspección sin modificar fuentes originales.

## Participación y alcance

Desarrollo de flujos de importación y generación documentado.

## Tecnologías

Python, Flask, SQLAlchemy, SQLite, openpyxl, ReportLab, Excel.

## Arquitectura

Aplicación web con importación sobre copias y almacenamiento local de cambios.

## Funcionalidades

- Seguimiento de circuitos y pruebas
- Relación entre cédulas y reportes
- Edición controlada y exportación
- Plantillas XLSX y vistas PDF
- Seguimiento de liberaciones

## Integraciones

- Excel se lee en modo de solo lectura
- Conversión PDF depende del entorno de escritorio

## Seguridad

La documentación separa fuentes originales y salidas de trabajo.

## Testing y calidad

Se localizaron validaciones de importación y formatos. No se procesaron fuentes reales.

## Evolución técnica

Los formatos editables conservan las plantillas de origen.

## Origen y alcance de la evidencia

Monorepo local.

## Evidencias visuales

Evidencia visual corporativa pendiente de autorización de divulgación. Se ofrece documentación conceptual sanitizada.

## Limitaciones

La fidelidad visual y reglas de cada formato requieren revisión de calidad.

## Enlaces públicos permitidos

[Catálogo](../README.md) · [Cobertura](../docs/portfolio-coverage.md) · [Calidad](../engineering/quality-assurance.md)

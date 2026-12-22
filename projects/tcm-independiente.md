# TCM · Aplicación independiente

**Tipo** Aplicación independiente · **Estado** Fase parcial de desarrollo

## Descripción y problema

Explora una plataforma aislada de inventario de herramientas.

## Participación y alcance

Diseño y validación técnica documentados para la línea independiente.

## Tecnologías

Python, FastAPI, SQLAlchemy, Alembic, PostgreSQL, React, TypeScript, Vite, Docker.

## Arquitectura

API y frontend independientes con transacciones para recepciones y libro de movimientos.

## Funcionalidades

- Sesiones y permisos
- Catálogo y personal provisional
- Recepciones idempotentes
- Tablero y búsqueda paginada

## Integraciones

- Inspección y diagnóstico offline de fuentes heredadas
- La integración definitiva requiere conciliación

## Seguridad

CSRF, hash de contraseñas, control de sesión y validación transaccional.

## Testing y calidad

El informe local describe pruebas SQLite y PostgreSQL aislado, compilación y pruebas de concurrencia. No se repitieron en esta auditoría.

## Evolución técnica

El alcance independiente se diferencia del trabajo de integración Laravel.

## Origen y alcance de la evidencia

Referencia local independiente dentro del trabajo de TCM.

## Evidencias visuales

Evidencia visual corporativa pendiente de autorización de divulgación. Se ofrece documentación conceptual sanitizada.

## Limitaciones

No acredita sustitución productiva. Movimientos completos, documentos y migración definitiva quedaron pendientes en esta línea.

## Enlaces públicos permitidos

[Catálogo](../README.md) · [Cobertura](../docs/portfolio-coverage.md) · [Calidad](../engineering/quality-assurance.md)

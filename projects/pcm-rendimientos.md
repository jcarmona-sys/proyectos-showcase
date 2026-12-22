# PCM · Rendimientos

**Tipo** Aplicación independiente · **Estado** En desarrollo

## Descripción y problema

Consolida avance físico-financiero y rendimientos de cuadrillas.

## Participación y alcance

Desarrollo y validación de módulos de avance documentados; revisión de reglas con responsables.

## Tecnologías

TypeScript, Node.js, Express, Prisma, PostgreSQL, React, Vite, Recharts, Docker.

## Arquitectura

API REST con persistencia relacional y cliente React. Servicios separados calculan rendimientos y agregados.

## Funcionalidades

- Registro diario y obstrucciones
- BOQ y catálogos
- Avance adicional y tablas financieras
- Dashboard y curva S
- Reporte diario imprimible

## Integraciones

- Importadores de referencia con conciliación
- La integración con otros módulos requiere acuerdos de identidad

## Seguridad

JWT, permisos por rol y validación de entradas.

## Testing y calidad

Se identificaron pruebas de API, cálculos y frontend. La captura de demostración no sustituye la validación de negocio.

## Evolución técnica

La aplicación evolucionó hacia un tablero ejecutivo con filtros y reportes.

## Origen y alcance de la evidencia

Monorepo local.

## Evidencias visuales

Evidencia visual corporativa pendiente de autorización de divulgación. Se ofrece documentación conceptual sanitizada.

## Limitaciones

El plan lineal y los datos sin evaluar se identifican como tales; algunos cálculos requieren definición de negocio.

## Enlaces públicos permitidos

[Catálogo](../README.md) · [Cobertura](../docs/portfolio-coverage.md) · [Calidad](../engineering/quality-assurance.md)

# TCM · Tool Control Management

**Tipo** Módulo en integración · **Estado** Revisión funcional con pendientes

## Descripción y problema

Busca controlar herramientas y conservar trazabilidad de movimientos y custodia por proyecto.

## Participación y alcance

Implementación y revisión técnica documentadas en la línea independiente y la integración. Aprobación operativa a cargo de responsables.

## Tecnologías

PHP, Laravel, Livewire, Eloquent; Python, FastAPI, PostgreSQL, React y Docker en la implementación independiente.

## Arquitectura

La línea independiente y la integración Laravel son implementaciones distintas. La integración reutiliza permisos y referencias corporativas.

## Funcionalidades

- Catálogo e inventario
- Recepciones y movimientos auditados
- Resguardos, requisiciones, incidentes y retornos en revisión
- Consulta de no adeudos y vistas previas documentales
- E-001-01 para incidentes y E-001-02 para retornos y envíos
- E-001-03 para resguardos y E-001-06 para requisiciones

## Integraciones

- Consulta de personal y proyectos con alcance autorizado
- Vistas previas documentales sujetas a reglas de emisión

## Seguridad

Permisos por proyecto, validaciones de inventario y trazabilidad de movimientos.

## Testing y calidad

La documentación registra pruebas aisladas de transacciones, idempotencia y concurrencia y revisiones de interfaz. La aceptación formal sigue pendiente; no se ejecutaron pruebas productivas.

## Evolución técnica

La línea independiente inició con catálogo y recepciones. La integración local incorpora flujos adicionales con revisión operativa.

## Origen y alcance de la evidencia

Monorepo y referencias de desarrollo locales.

## Evidencias visuales

Evidencia visual corporativa pendiente de autorización de divulgación. Se ofrece documentación conceptual sanitizada.

## Limitaciones

E-001-05 mantiene vista previa no emitida hasta acreditar liberaciones y firmas externas. La fidelidad y aceptación documental requieren revisión humana.

## Enlaces públicos permitidos

[Catálogo](../README.md) · [Cobertura](../docs/portfolio-coverage.md) · [Calidad](../engineering/quality-assurance.md)

[Arquitectura conceptual](../architecture/ecosystem.md)

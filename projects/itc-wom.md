# WOM · Work Order Management

**Tipo** Módulo y línea de desarrollo · **Estado** Implementación integrada en revisión

## Descripción y problema

Gestiona órdenes, tiempo extra, trabajos adicionales, obstrucciones y solicitudes de equipo con trazabilidad.

## Participación y alcance

Trabajo verificable en servicios, vistas, pruebas y documentación WOM. Integración compartida con los responsables de la suite.

## Tecnologías

PHP, Laravel, Livewire, Blade, Eloquent, MariaDB, PHPUnit; Python para composición documental.

## Arquitectura

Servicios de dominio y políticas sobre registros por proyecto. Los documentos conservan selecciones históricas y versionado de edición.

## Funcionalidades

- WOD, OTR, AWR, WOB y EQR/EQP según versión
- Catálogos y grupos con personal OM
- Horarios y cálculo de tiempo
- Firmantes y snapshots documentales
- PDF por módulo y estados
- Importación con diagnóstico y conciliación

## Integraciones

- Proyectos y personal OM como referencias
- EQM para equipos equivalentes, sujeto a correspondencia
- Relaciones futuras con PCM y MCM dependen de contratos de integración

## Seguridad

Autenticación, permisos de módulo, ACL de proyecto, transacciones, bloqueo optimista y bajas lógicas.

## Testing y calidad

La entrega local documenta pruebas de acceso, políticas, estados, importación, PDF y concurrencia. Se revisaron archivos de prueba; no se reejecutaron aquí.

## Evolución técnica

La adaptación Python/Access precede a Laravel/Livewire. Existe también una réplica independiente con alcance menor.

## Origen y alcance de la evidencia

Monorepo, repositorios independientes y documentación local de entrega.

## Evidencias visuales

Evidencia visual corporativa pendiente de autorización de divulgación. Se ofrece documentación conceptual sanitizada.

## Limitaciones

La integración local tiene cambios posteriores a la entrega base. No se acredita despliegue productivo ni importación definitiva.

## Enlaces públicos permitidos

[Catálogo](../README.md) · [Cobertura](../docs/portfolio-coverage.md) · [Calidad](../engineering/quality-assurance.md)

[Arquitectura conceptual](../architecture/ecosystem.md)

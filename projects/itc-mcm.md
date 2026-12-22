# MCM · Material Control Management

**Tipo** Aplicación web · **Estado** Fase de catálogo

## Descripción y problema

Centraliza el catálogo de materiales y controla acceso por proyecto.

## Participación y alcance

Implementación de catálogo y administración descrita en la documentación local.

## Tecnologías

TypeScript, Express, Prisma, PostgreSQL, React, Vite, JWT.

## Arquitectura

API con catálogo global y contexto autorizado por proyecto; frontend separado.

## Funcionalidades

- Catálogo con búsqueda y baja lógica
- Administración de usuarios y asignaciones
- Perfil y cambio de contraseña
- Auditoría de cuentas

## Integraciones

- Referencias previstas a WOM y PCM con identidad pendiente de acordar

## Seguridad

Validación de proyecto por solicitud, roles y revocación de sesiones.

## Testing y calidad

Se localizaron pruebas de API en memoria y pruebas de interfaz. El estado desplegado requiere comprobación separada.

## Evolución técnica

La administración de cuentas amplió la fase inicial de catálogo.

## Origen y alcance de la evidencia

Monorepo local.

## Evidencias visuales

Evidencia visual corporativa pendiente de autorización de divulgación. Se ofrece documentación conceptual sanitizada.

## Limitaciones

Recepciones, emisiones y devoluciones requieren fases posteriores.

## Enlaces públicos permitidos

[Catálogo](../README.md) · [Cobertura](../docs/portfolio-coverage.md) · [Calidad](../engineering/quality-assurance.md)

[Arquitectura conceptual](../architecture/ecosystem.md)

# Portafolio técnico

Este repositorio publico documenta el alcance funcional de los proyectos del ingeniero en sistemas
`Javier Carmona González` sin exponer el codigo fuente de los repositorios privados.

La idea es que cualquier persona pueda entender que resuelve cada proyecto,
que modulos incluye, que tecnologia usa y que evidencia visual existe, aunque
el repositorio original permanezca privado por contener logica interna,
integraciones, rutas de red, datos operativos o configuraciones sensibles.

## Repositorios documentados

| Proyecto | Tipo | Estado publico del codigo | Ficha |
| --- | --- | --- | --- |
| ITC | Monorepo de apps internas | Privado | [Ver alcance](projects/itc.md) |
| ITC-DOC | Control documental web | Privado | [Ver alcance](projects/itc-doc.md) |
| ITC-DocList | Lista documental CRUD y sincronización | Privado | [Ver alcance](projects/itc-doclist.md) |
| Nexo | Asistencia remota | Privado | [Ver alcance](projects/nexo.md) |
| Enrique | Bot musical para Discord | Privado | [Ver alcance](projects/enrique.md) |
| Ventas | Sistema comercial Flask | Privado | [Ver alcance](projects/ventas.md) |
| CreationTools v1 | Utilidades locales Python | Privado | [Ver alcance](projects/creationtools.md) |
| SEDESOQ Residentes Servicio | Prototipo inicial | Publico | [Ver alcance](projects/sedesoq-residentes-servicio.md) |

## Vista rapida

### ITC

Suite interna con resguardos, inventario, visor/editor PDF, operacion WOM web
(WOD, OTR, AWR, WOB, EQUIPO), gestion CM/PCM y PCM 2.0, emision de DC-3 y
credenciales (DC3c), formatos oficiales (RPTc) y control documental integrado.

![ITC Inventario](assets/screenshots/itc/inventario-equipos.png)

### ITC-DocList

Lista documental responsive con CRUD, sincronización Excel/SQLite y persistencia de cambios.

![ITC-DocList](assets/screenshots/itc-doclist/dashboard.png)

### Nexo

Base de plataforma para asistencia remota con backend FastAPI, autenticacion
JWT, registro de dispositivos, agente de pantalla y visor WebSocket.

![Panel Nexo](assets/screenshots/nexo/nexo-dashboard.png)

### Enrique

Bot musical multiusuario para Discord con cola, comandos slash, voz,
transcripcion local, TTS en espanol, memoria y estadisticas.

![Enrique](assets/screenshots/enrique/overview.png)

### Ventas

Aplicacion web comercial para inventario, clientes, ventas, facturacion,
reportes y usuarios.

![Ventas dashboard](assets/screenshots/ventas/dashboard.png)

## Criterio de publicacion

- No se publica codigo fuente de repos privados.
- No se publican credenciales, tokens, bases de datos, respaldos ni logs.
- Las rutas internas y datos operativos se omiten o se describen de forma
  general.
- Las capturas se usan como evidencia visual del alcance implementado.
- Las fichas se escriben para evaluacion, consulta y presentacion del trabajo.

## Ultima revision

Documentacion generada a partir de los repositorios internos revisados el
2026-09-08 (ITC: WOM/ACCDBweb, CM/PCM y DC3c). El resto de fichas conservan su
revision previa del 2026-07-07.

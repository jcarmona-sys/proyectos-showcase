# ITC

Monorepo de aplicaciones internas para digitalizar procesos administrativos,
control operativo y documentos de In Time Control.

Repositorio original: `jcarmona-sys/ITC`
Visibilidad del codigo: privado

## Alcance

ITC concentra varias aplicaciones que comparten una misma linea operativa:
reducir controles manuales, reemplazar archivos dispersos y dar trazabilidad a
procesos internos. Cada modulo preserva la operacion heredada (Access, Excel,
plantillas oficiales de Word y PowerPoint) mientras expone una capa web o de
escritorio moderna encima.

## Modulos principales

| Modulo | Funcion |
| --- | --- |
| ITC Resguardos | Control de resguardos, firmas, usuarios y PDF de entrega |
| ITC Inventario | Alta, consulta y control de equipos y consumibles |
| ITC IntroPDF | Herramienta desktop para visualizar, organizar y editar PDF |
| ITC ACCDBweb / WOM | Operacion web de flujos WOM migrados desde Access (WOD, OTR, AWR, WOB, EQUIPO) |
| ITC CM/PCM | Gestion web de Construction Management y Project Control Management sobre los Access heredados; incluye PCM 2.0 (flujo RDO tipo AutoLink) |
| ITC DC3c | App de escritorio para personal autorizado y emision de DC-3, credenciales y constancias desde plantillas oficiales |
| ITC RPTc | Reportes y formatos oficiales de continuidad, aislamiento y soporteria |
| ITC-DOC / DocList | Control documental web y lista documental CRUD con sincronizacion |

## Funcionalidades destacadas

- Autenticacion, hash de credenciales (scrypt) y control de roles.
- CRUD de inventario, consumibles, usuarios, resguardos, personal y catalogos.
- Firmas digitales, instantaneas de firmantes por emision y generacion de PDF corporativo.
- Formularios web responsivos para WOM (WOD, OTR, AWR, WOB, EQUIPO) con bloqueo concurrente.
- Reportes vectoriales planos (no editables) reconstruidos conforme a los formatos oficiales.
- Emision unitaria y masiva de DC-3, credenciales y constancias con folios mensuales unicos y validacion QR publica.
- Tablero de clima del sitio (Open-Meteo) y busqueda predictiva sobre catalogos en PCM 2.0.
- Sincronizacion bidireccional con bases Access y APIs de solo lectura entre modulos para no duplicar datos.
- Tema claro/oscuro en modulos web y desktop, con repintado consistente al alternar tema.
- Operacion primario/respaldo coordinada (sitios `.10` y `.119`) y arranque como tarea programada de Windows.
- Pruebas de control, integridad, concurrencia, capacidad y validacion de PDF.
- Flujo de ramas por ambiente: desarrollo, QA y produccion.

## Stack

| Area | Tecnologia |
| --- | --- |
| Apps web internas | Node.js, Express, HTML, CSS, JavaScript |
| WOM / CM-PCM / DC3c | Python (FastAPI / Flask / PySide6-Tk), SQLite, MySQL, Access ACCDB |
| Persistencia local | SQLite, Excel de intercambio |
| PDF y formatos | ReportLab, PyMuPDF, pikepdf, plantillas Word/PowerPoint |
| Integraciones | PowerShell DAO sobre Access, API de solo lectura entre modulos, Open-Meteo, GitHub Pages para validacion QR |
| Calidad | Pruebas automatizadas, suites de capacidad, auditoria npm, validacion Python |

## Capturas

### Resguardos

| Acceso | Listado | Usuarios |
| --- | --- | --- |
| ![Acceso a Resguardos](../assets/screenshots/itc/resguardos-login.png) | ![Listado de Resguardos](../assets/screenshots/itc/resguardos-listado.png) | ![Usuarios de Resguardos](../assets/screenshots/itc/resguardos-usuarios.png) |

### Inventario

| Inicio | Equipos | Consumibles |
| --- | --- | --- |
| ![Inicio Inventario](../assets/screenshots/itc/inventario-inicio.png) | ![Equipos Inventario](../assets/screenshots/itc/inventario-equipos.png) | ![Consumibles Inventario](../assets/screenshots/itc/inventario-consumibles.png) |

### Intro PDF

| Tema oscuro | Tema claro | Comentarios |
| --- | --- | --- |
| ![Intro PDF oscuro](../assets/screenshots/itc/intro-pdf-dark.png) | ![Intro PDF claro](../assets/screenshots/itc/intro-pdf-light.png) | ![Intro PDF comentarios](../assets/screenshots/itc/intro-pdf-comments.png) |

### ACCDBweb / WOM

Operacion web de los flujos WOM migrados desde Access. Comparte runtime,
sincronizacion y cache SQLite entre WOD y OTR; AWR, WOB y EQUIPO se
reconstruyen digitalmente conforme a los formatos oficiales y se generan como
PDF carta vectorial no editable.

| Inicio WOM | Lista OTR | Formulario OTR |
| --- | --- | --- |
| ![Inicio WOM](../assets/screenshots/itc/wom-inicio-2026.png) | ![Lista OTR](../assets/screenshots/itc/otrs_escritorio.png) | ![Formulario OTR](../assets/screenshots/itc/otr_form_escritorio.png) |

| Formulario WOD | Lista AWR | Modulo EQUIPO |
| --- | --- | --- |
| ![Formulario WOD](../assets/screenshots/itc/wod_form_escritorio.png) | ![Lista AWR](../assets/screenshots/itc/wom-awr-2026.png) | ![Modulo EQUIPO](../assets/screenshots/itc/wom-equipo-2026.png) |

| Formato OTR (PDF) | Formato AWR (PDF) |
| --- | --- |
| ![Formato OTR](../assets/screenshots/itc/wom-formato-otr.png) | ![Formato AWR](../assets/screenshots/itc/wom-formato-awr.png) |

### CM / PCM

Gestion web de Construction Management y Project Control Management sobre los
Access heredados, con nombres funcionales en espanol, validacion de tipos,
paginacion y CRUD sobre tablas operativas. PCM 2.0 replica el flujo de reporte
diario de obra (RDO) tipo AutoLink en una base SQL local aislada e incorpora un
tablero de clima del sitio y busqueda predictiva sobre catalogos.

| Inicio CM/PCM | Panel CM | Panel PCM |
| --- | --- | --- |
| ![Inicio CM/PCM](../assets/screenshots/itc-cm-pcm/inicio.png) | ![Panel CM](../assets/screenshots/itc-cm-pcm/cm-panel.png) | ![Panel PCM](../assets/screenshots/itc-cm-pcm/pcm-panel.png) |

### DC3c

Aplicacion de escritorio local para administrar personal autorizado y emitir
DC-3, credenciales de acceso y constancias ITC desde las plantillas oficiales de
Word y PowerPoint. Folios mensuales unicos, historial auditable de emisiones,
catalogo de responsables de firma con instantanea por emision y validacion QR
publica por HTTPS.

| Sistema principal | Personal (tema oscuro) | Responsables y firmas |
| --- | --- | --- |
| ![Sistema principal](../assets/screenshots/itc-dc3c/sistema-principal.png) | ![Personal oscuro](../assets/screenshots/itc-dc3c/personal-oscuro.png) | ![Responsables](../assets/screenshots/itc-dc3c/responsables-oscuro.png) |

| DC-3 emitido | Constancia | Credencial firmada por HSE |
| --- | --- | --- |
| ![DC-3](../assets/screenshots/itc-dc3c/dc3-ejemplo.png) | ![Constancia](../assets/screenshots/itc-dc3c/constancia-ejemplo.png) | ![Credencial](../assets/screenshots/itc-dc3c/credencial-firma-hse.png) |

## Estado

Proyecto funcional en evolucion.

- **Resguardos, Inventario, IntroPDF**: en uso, con identidad visual corporativa unificada.
- **ACCDBweb / WOM**: en operacion; WOD, OTR, AWR, WOB y EQUIPO conectados, con esquema SQL principal (`wom_primary.sqlite`) como fuente autoritativa y Access como vista heredada. Operacion primario/respaldo documentada.
- **CM / PCM**: en construccion; el esquema SQL esta localizado y hay CRUD sobre tablas operativas. PCM 2.0 es una prueba aislada. Faltan autenticacion, auditoria y despliegue como servicio antes de QA.
- **DC3c**: version 1.6.0, con instalador empaquetado y suites de caja negra, capacidad y estabilidad.
- **RPTc**: formatos oficiales FOR-001 (soporteria), FOR-004 (aislamiento) y FOR-005 (continuidad) replicados en PDF; arranque automatico configurado.

El codigo permanece privado porque integra procesos internos, rutas de
despliegue, datos operativos y conectores con fuentes de la red ITC.

## Ultima revision

Fichas y capturas revisadas el 2026-09-08 contra los repositorios internos.

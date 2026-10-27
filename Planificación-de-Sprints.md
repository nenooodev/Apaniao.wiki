# Planificación de Sprints — Apañao

Planificación del MVP de Apañao en **6 sprints de una semana**, del **30/10/2026** al **10/12/2026**. Equipo de 5 personas, capacidad de **25 personas-día por sprint** (5 personas × 5 días). El seguimiento se hace en el [tablero del proyecto](https://github.com/users/nenooodev/projects/4) mediante el campo **Sprint**.

## Resumen

| Sprint | Inicio | Fin | Objetivo | Criterio medible (DoD) | Issues | Personas-día |
| :-- | :-- | :-- | :-- | :-- | :--: | --: |
| **Sprint 1** | 30/10/2026 | 05/11/2026 | Setup y arquitectura base | Backend responde `/health`; Atlas dev conectado; 6 esquemas definidos; frontend con 4 rutas; lint en verde. | 15 | 21.5 |
| **Sprint 2** | 06/11/2026 | 12/11/2026 | Autenticación y roles | Registro y login JWT funcionando; middleware protege endpoints; 3 rutas privadas devuelven 401 sin token; perfil y alérgenos editables. | 14 | 24.5 |
| **Sprint 3** | 13/11/2026 | 19/11/2026 | Core 1: despensa | CRUD completo de despensa verificado; modelo de menús creado; dashboard operativo. | 14 | 22.5 |
| **Sprint 4** | 20/11/2026 | 26/11/2026 | Core 2: menús y compra | Menú semanal creado y consultado; lista de la compra generada y sincronizada; vistas conectadas; build de producción sin errores. | 12 | 19.5 |
| **Sprint 5** | 27/11/2026 | 03/12/2026 | Testing y optimización | Suites unitarias, de integración y E2E en verde; 5 flujos críticos cubiertos; índices aplicados; 0 errores sin capturar. | 13 | 21.5 |
| **Sprint 6** | 04/12/2026 | 10/12/2026 | Despliegue y documentación | App accesible en URL pública; Vercel + Render + Atlas en producción; HTTPS y CORS correctos; documentación y wiki publicadas. | 15 | 17.0 |

## Secuencia

La secuencia sigue el orden lógico de construcción del producto: **1)** infraestructura y datos, **2)** acceso y seguridad, **3)** primera mitad del núcleo funcional, **4)** segunda mitad e integración completa, **5)** calidad y rendimiento, **6)** puesta en producción y entrega.

## Sprint 1 — Setup y arquitectura base

**Fechas:** 30/10/2026 → 05/11/2026  
**Carga:** 15 issues · 21.5 personas-día  
**Objetivo:** Backend responde `/health`; Atlas dev conectado; 6 esquemas definidos; frontend con 4 rutas; lint en verde.

### Entregables

- [ ] Repositorio con ramas, protección de `main` y README actualizado
- [ ] Proyecto backend con Node.js + Express y estructura de módulos
- [ ] Variables de entorno y `.env.example`
- [ ] Conexión a MongoDB Atlas de desarrollo
- [ ] Esquemas de usuarios, ingredientes, despensa, menús, comidas y lista de la compra
- [ ] Datos iniciales de desarrollo (seed)
- [ ] Frontend con React + Vite, React Router, Tailwind y estilos globales
- [ ] ESLint y Prettier configurados

### Issues

| # | Título | Categoría | Prioridad | Estimación (días) | Responsable |
| --: | :-- | :-- | :-- | --: | :-- |
| [#51](https://github.com/nenooodev/Apaniao/issues/51) | BE-01 — Inicializar el proyecto backend con Node.js y Express | Backend | Alta | 2 d | @nenooodev |
| [#52](https://github.com/nenooodev/Apaniao/issues/52) | BE-02 — Configurar variables de entorno y configuración del servidor | Backend | Alta | 1.5 d | @nenooodev |
| [#53](https://github.com/nenooodev/Apaniao/issues/53) | BE-03 — Conectar el backend con MongoDB Atlas | Backend | Alta | 1.5 d | @nenooodev |
| [#54](https://github.com/nenooodev/Apaniao/issues/54) | BE-04 — Crear la estructura de carpetas y módulos del backend | Backend | Alta | 1.5 d | @nenooodev |
| [#73](https://github.com/nenooodev/Apaniao/issues/73) | FE-01 — Inicializar el proyecto frontend con React y Vite | Frontend | Alta | 1.5 d | @afriiProgramacion |
| [#74](https://github.com/nenooodev/Apaniao/issues/74) | FE-02 — Configurar React Router y las rutas de la aplicación | Frontend | Alta | 1 d | @afriiProgramacion |
| [#75](https://github.com/nenooodev/Apaniao/issues/75) | FE-03 — Configurar Tailwind CSS y los estilos globales | Frontend | Alta | 1.5 d | @afriiProgramacion |
| [#76](https://github.com/nenooodev/Apaniao/issues/76) | FE-04 — Configurar el cliente HTTP para comunicarse con el backend | Frontend | Alta | 1 d | @afriiProgramacion |
| [#97](https://github.com/nenooodev/Apaniao/issues/97) | DB-01 — Definir el esquema de usuarios en MongoDB | Base de datos | Alta | 1.5 d | @aaron050223 |
| [#98](https://github.com/nenooodev/Apaniao/issues/98) | DB-02 — Definir el esquema de ingredientes | Base de datos | Alta | 1.5 d | @aaron050223 |
| [#99](https://github.com/nenooodev/Apaniao/issues/99) | DB-03 — Definir el esquema de despensa | Base de datos | Alta | 1.5 d | @aaron050223 |
| [#100](https://github.com/nenooodev/Apaniao/issues/100) | DB-04 — Definir el esquema de menús y comidas | Base de datos | Alta | 1.5 d | @aaron050223 |
| [#101](https://github.com/nenooodev/Apaniao/issues/101) | DB-05 — Definir el esquema de listas de la compra | Base de datos | Alta | 1.5 d | @aaron050223 |
| [#102](https://github.com/nenooodev/Apaniao/issues/102) | DB-06 — Definir relaciones y referencias entre documentos | Base de datos | Alta | 1.5 d | @aaron050223 |
| [#107](https://github.com/nenooodev/Apaniao/issues/107) | DB-11 — Preparar datos iniciales de desarrollo | Base de datos | Media | 1 d | @aaron050223 |

## Sprint 2 — Autenticación y roles

**Fechas:** 06/11/2026 → 12/11/2026  
**Carga:** 14 issues · 24.5 personas-día  
**Objetivo:** Registro y login JWT funcionando; middleware protege endpoints; 3 rutas privadas devuelven 401 sin token; perfil y alérgenos editables.

### Entregables

- [ ] Endpoints de registro y login con JWT
- [ ] Hash de contraseñas con bcrypt y middleware de autenticación
- [ ] Consulta y actualización de perfil y alérgenos
- [ ] Pantallas de registro, login, perfil y alérgenos
- [ ] Gestión global de sesión y protección de rutas privadas
- [ ] Validaciones de modelo y aislamiento de datos por usuario

### Issues

| # | Título | Categoría | Prioridad | Estimación (días) | Responsable |
| --: | :-- | :-- | :-- | --: | :-- |
| [#55](https://github.com/nenooodev/Apaniao/issues/55) | BE-05 — Implementar el modelo de usuario | Backend | Alta | 1 d | @nenooodev |
| [#56](https://github.com/nenooodev/Apaniao/issues/56) | BE-06 — Implementar el registro de usuarios | Backend | Alta | 2 d | @nenooodev |
| [#57](https://github.com/nenooodev/Apaniao/issues/57) | BE-07 — Implementar el inicio de sesión con JWT | Backend | Alta | 2 d | @nenooodev |
| [#58](https://github.com/nenooodev/Apaniao/issues/58) | BE-08 — Implementar middleware de autenticación | Backend | Alta | 1.5 d | @nenooodev |
| [#59](https://github.com/nenooodev/Apaniao/issues/59) | BE-09 — Implementar consulta y actualización del perfil | Backend | Alta | 2 d | @nenooodev |
| [#60](https://github.com/nenooodev/Apaniao/issues/60) | BE-10 — Implementar la gestión de alérgenos del usuario | Backend | Alta | 2 d | @nenooodev |
| [#77](https://github.com/nenooodev/Apaniao/issues/77) | FE-05 — Implementar el sistema global de gestión de sesión | Frontend | Alta | 1.5 d | @afriiProgramacion |
| [#78](https://github.com/nenooodev/Apaniao/issues/78) | FE-06 — Crear la página de registro | Frontend | Alta | 2 d | @afriiProgramacion |
| [#79](https://github.com/nenooodev/Apaniao/issues/79) | FE-07 — Crear la página de inicio de sesión | Frontend | Alta | 2 d | @afriiProgramacion |
| [#80](https://github.com/nenooodev/Apaniao/issues/80) | FE-08 — Implementar la protección de rutas privadas | Frontend | Alta | 1.5 d | @afriiProgramacion |
| [#81](https://github.com/nenooodev/Apaniao/issues/81) | FE-09 — Crear la página de perfil del usuario | Frontend | Media | 2 d | @pablitoclavito04 |
| [#82](https://github.com/nenooodev/Apaniao/issues/82) | FE-10 — Crear la interfaz de gestión de alérgenos | Frontend | Media | 2 d | @pablitoclavito04 |
| [#103](https://github.com/nenooodev/Apaniao/issues/103) | DB-07 — Definir validaciones y restricciones de los modelos | Base de datos | Media | 1.5 d | @aaron050223 |
| [#105](https://github.com/nenooodev/Apaniao/issues/105) | DB-09 — Garantizar el aislamiento de datos por usuario | Base de datos | Alta | 1.5 d | @aaron050223 |

## Sprint 3 — Core 1: despensa

**Fechas:** 13/11/2026 → 19/11/2026  
**Carga:** 14 issues · 22.5 personas-día  
**Objetivo:** CRUD completo de despensa verificado; modelo de menús creado; dashboard operativo.

### Entregables

- [ ] CRUD de despensa: consulta, alta, edición y borrado
- [ ] Modelo de menús y comidas
- [ ] Creación y gestión de menús
- [ ] Vistas de despensa, formularios de alta/edición y dashboard
- [ ] Vista y formulario de planificación de menús

### Issues

| # | Título | Categoría | Prioridad | Estimación (días) | Responsable |
| --: | :-- | :-- | :-- | --: | :-- |
| [#61](https://github.com/nenooodev/Apaniao/issues/61) | BE-11 — Implementar el modelo de ingredientes | Backend | Media | 1 d | @nenooodev |
| [#62](https://github.com/nenooodev/Apaniao/issues/62) | BE-12 — Implementar el modelo de despensa | Backend | Media | 1.5 d | @nenooodev |
| [#63](https://github.com/nenooodev/Apaniao/issues/63) | BE-13 — Implementar la consulta de la despensa | Backend | Media | 1.5 d | @nenooodev |
| [#64](https://github.com/nenooodev/Apaniao/issues/64) | BE-14 — Implementar el alta de ingredientes en la despensa | Backend | Media | 1.5 d | @nenooodev |
| [#65](https://github.com/nenooodev/Apaniao/issues/65) | BE-15 — Implementar la actualización de ingredientes de la despensa | Backend | Media | 1.5 d | @nenooodev |
| [#66](https://github.com/nenooodev/Apaniao/issues/66) | BE-16 — Implementar la eliminación de ingredientes de la despensa | Backend | Media | 1 d | @nenooodev |
| [#67](https://github.com/nenooodev/Apaniao/issues/67) | BE-17 — Implementar el modelo de menús y comidas | Backend | Media | 2 d | @nenooodev |
| [#68](https://github.com/nenooodev/Apaniao/issues/68) | BE-18 — Implementar la creación y gestión de menús | Backend | Media | 2 d | @nenooodev |
| [#83](https://github.com/nenooodev/Apaniao/issues/83) | FE-11 — Crear la página principal o dashboard | Frontend | Media | 2 d | @pablitoclavito04 |
| [#84](https://github.com/nenooodev/Apaniao/issues/84) | FE-12 — Crear la vista de la despensa | Frontend | Media | 1.5 d | @pablitoclavito04 |
| [#85](https://github.com/nenooodev/Apaniao/issues/85) | FE-13 — Crear el formulario para añadir ingredientes a la despensa | Frontend | Media | 1.5 d | @pablitoclavito04 |
| [#86](https://github.com/nenooodev/Apaniao/issues/86) | FE-14 — Implementar la edición y eliminación de ingredientes en la despensa | Frontend | Media | 1.5 d | @pablitoclavito04 |
| [#87](https://github.com/nenooodev/Apaniao/issues/87) | FE-15 — Crear la vista de planificación de menús | Frontend | Media | 2 d | @pablitoclavito04 |
| [#88](https://github.com/nenooodev/Apaniao/issues/88) | FE-16 — Crear el formulario de creación y edición de menús | Frontend | Media | 2 d | @pablitoclavito04 |

## Sprint 4 — Core 2: menús y compra

**Fechas:** 20/11/2026 → 26/11/2026  
**Carga:** 12 issues · 19.5 personas-día  
**Objetivo:** Menú semanal creado y consultado; lista de la compra generada y sincronizada; vistas conectadas; build de producción sin errores.

### Entregables

- [ ] Consulta de menús planificados
- [ ] Modelo de lista de la compra y sincronización automática desde el menú
- [ ] Vistas de menús y lista de la compra
- [ ] Estados de carga, errores y confirmaciones; diseño responsive
- [ ] Navegación común y todas las vistas conectadas al backend
- [ ] Cierre de sesión y persistencia; conexión segura a Atlas

### Issues

| # | Título | Categoría | Prioridad | Estimación (días) | Responsable |
| --: | :-- | :-- | :-- | --: | :-- |
| [#69](https://github.com/nenooodev/Apaniao/issues/69) | BE-19 — Implementar la consulta de menús | Backend | Media | 1.5 d | @nenooodev |
| [#70](https://github.com/nenooodev/Apaniao/issues/70) | BE-20 — Implementar el modelo de lista de la compra | Backend | Media | 1 d | @nenooodev |
| [#71](https://github.com/nenooodev/Apaniao/issues/71) | BE-21 — Implementar la generación y sincronización de la lista de la compra | Backend | Media | 2.5 d | @nenooodev |
| [#89](https://github.com/nenooodev/Apaniao/issues/89) | FE-17 — Implementar la consulta de los menús planificados | Frontend | Media | 1.5 d | @afriiProgramacion |
| [#90](https://github.com/nenooodev/Apaniao/issues/90) | FE-18 — Crear la vista de la lista de la compra | Frontend | Media | 2.5 d | @afriiProgramacion |
| [#91](https://github.com/nenooodev/Apaniao/issues/91) | FE-19 — Implementar la sincronización visual de la lista de la compra | Frontend | Media | 2 d | @afriiProgramacion |
| [#92](https://github.com/nenooodev/Apaniao/issues/92) | FE-20 — Implementar estados de carga, errores y confirmaciones | Frontend | Media | 1.5 d | @afriiProgramacion |
| [#93](https://github.com/nenooodev/Apaniao/issues/93) | FE-21 — Implementar diseño responsive para móvil y escritorio | Frontend | Media | 1.5 d | @pablitoclavito04 |
| [#94](https://github.com/nenooodev/Apaniao/issues/94) | FE-22 — Implementar navegación y elementos comunes de la interfaz | Frontend | Media | 1.5 d | @pablitoclavito04 |
| [#95](https://github.com/nenooodev/Apaniao/issues/95) | FE-23 — Conectar todas las vistas con los endpoints del backend | Frontend | Media | 2 d | @pablitoclavito04 |
| [#96](https://github.com/nenooodev/Apaniao/issues/96) | FE-24 — Implementar cierre de sesión y persistencia de sesión | Frontend | Media | 1 d | @pablitoclavito04 |
| [#106](https://github.com/nenooodev/Apaniao/issues/106) | DB-10 — Configurar la conexión segura a MongoDB Atlas | Base de datos | Media | 1 d | @aaron050223 |

## Sprint 5 — Testing y optimización

**Fechas:** 27/11/2026 → 03/12/2026  
**Carga:** 13 issues · 21.5 personas-día  
**Objetivo:** Suites unitarias, de integración y E2E en verde; 5 flujos críticos cubiertos; índices aplicados; 0 errores sin capturar.

### Entregables

- [ ] Entorno de pruebas del backend
- [ ] Tests de registro/autenticación, perfil, alérgenos, despensa, menús y lista de la compra
- [ ] Validación de protección de rutas y datos privados
- [ ] Pruebas de integración frontend-backend y funcionales del MVP
- [ ] Índices de MongoDB y revisión de rendimiento
- [ ] Validación de datos y manejo global de errores; refactor

### Issues

| # | Título | Categoría | Prioridad | Estimación (días) | Responsable |
| --: | :-- | :-- | :-- | --: | :-- |
| [#72](https://github.com/nenooodev/Apaniao/issues/72) | BE-22 — Implementar validación de datos y manejo global de errores | Backend | Alta | 1.5 d | @nenooodev |
| [#104](https://github.com/nenooodev/Apaniao/issues/104) | DB-08 — Crear índices para optimizar las consultas | Base de datos | Media | 1 d | @aaron050223 |
| [#109](https://github.com/nenooodev/Apaniao/issues/109) | QA-01 — Configurar el entorno de pruebas del backend | QA | Media | 2 d | @apergom |
| [#110](https://github.com/nenooodev/Apaniao/issues/110) | QA-02 — Crear pruebas del registro y autenticación | QA | Media | 1.5 d | @apergom |
| [#111](https://github.com/nenooodev/Apaniao/issues/111) | QA-03 — Crear pruebas de consulta y actualización del perfil | QA | Media | 1.5 d | @apergom |
| [#112](https://github.com/nenooodev/Apaniao/issues/112) | QA-04 — Crear pruebas de gestión de alérgenos | QA | Media | 1.5 d | @apergom |
| [#113](https://github.com/nenooodev/Apaniao/issues/113) | QA-05 — Crear pruebas de las operaciones de despensa | QA | Media | 1.5 d | @apergom |
| [#114](https://github.com/nenooodev/Apaniao/issues/114) | QA-06 — Crear pruebas de planificación y consulta de menús | QA | Media | 1.5 d | @apergom |
| [#115](https://github.com/nenooodev/Apaniao/issues/115) | QA-07 — Crear pruebas de generación y sincronización de la lista de la compra | QA | Media | 1.5 d | @apergom |
| [#116](https://github.com/nenooodev/Apaniao/issues/116) | QA-08 — Crear pruebas de los formularios y flujos principales del frontend | QA | Media | 1.5 d | @apergom |
| [#117](https://github.com/nenooodev/Apaniao/issues/117) | QA-09 — Validar la protección de rutas y el acceso a datos privados | QA | Media | 1.5 d | @apergom |
| [#118](https://github.com/nenooodev/Apaniao/issues/118) | QA-10 — Realizar pruebas de integración frontend-backend | QA | Media | 2.5 d | @apergom |
| [#119](https://github.com/nenooodev/Apaniao/issues/119) | QA-11 — Realizar pruebas funcionales completas del MVP | QA | Alta | 2.5 d | @apergom |

## Sprint 6 — Despliegue y documentación

**Fechas:** 04/12/2026 → 10/12/2026  
**Carga:** 15 issues · 17.0 personas-día  
**Objetivo:** App accesible en URL pública; Vercel + Render + Atlas en producción; HTTPS y CORS correctos; documentación y wiki publicadas.

### Entregables

- [ ] Repositorio y variables de entorno preparados para producción
- [ ] MongoDB Atlas de producción y backend desplegado en Render
- [ ] Frontend desplegado en Vercel, CORS y URLs de producción
- [ ] Dominio, HTTPS, verificación del MVP y monitorización básica
- [ ] Documentación de instalación, configuración y despliegue
- [ ] Documentación de modelos de datos y wiki de planificación

### Issues

| # | Título | Categoría | Prioridad | Estimación (días) | Responsable |
| --: | :-- | :-- | :-- | --: | :-- |
| [#108](https://github.com/nenooodev/Apaniao/issues/108) | DB-12 — Documentar los modelos y la estructura de datos | Base de datos | Baja | 1 d | @aaron050223 |
| [#120](https://github.com/nenooodev/Apaniao/issues/120) | OPS-01 — Preparar el repositorio para el despliegue | DevOps | Media | 1.5 d | @apergom |
| [#121](https://github.com/nenooodev/Apaniao/issues/121) | OPS-02 — Configurar las variables de entorno de producción | DevOps | Media | 1 d | @apergom |
| [#122](https://github.com/nenooodev/Apaniao/issues/122) | OPS-03 — Configurar el entorno de producción de MongoDB Atlas | DevOps | Alta | 1 d | @apergom |
| [#123](https://github.com/nenooodev/Apaniao/issues/123) | OPS-04 — Desplegar el backend en Render | DevOps | Alta | 1.5 d | @apergom |
| [#124](https://github.com/nenooodev/Apaniao/issues/124) | OPS-05 — Configurar CORS y las comunicaciones entre frontend y backend | DevOps | Alta | 1 d | @apergom |
| [#125](https://github.com/nenooodev/Apaniao/issues/125) | OPS-06 — Desplegar el frontend en Vercel | DevOps | Media | 1 d | @apergom |
| [#126](https://github.com/nenooodev/Apaniao/issues/126) | OPS-07 — Configurar las URLs de producción y la conexión con la API | DevOps | Media | 1 d | @apergom |
| [#127](https://github.com/nenooodev/Apaniao/issues/127) | OPS-08 — Configurar el dominio y los ajustes de HTTPS, si corresponde | DevOps | Media | 1.5 d | @apergom |
| [#128](https://github.com/nenooodev/Apaniao/issues/128) | OPS-09 — Verificar el funcionamiento del MVP desplegado | DevOps | Media | 1 d | @apergom |
| [#129](https://github.com/nenooodev/Apaniao/issues/129) | OPS-10 — Configurar registros y monitorización básica de errores | DevOps | Media | 1 d | @apergom |
| [#130](https://github.com/nenooodev/Apaniao/issues/130) | OPS-11 — Documentar la instalación, configuración y despliegue del proyecto | DevOps | Baja | 2 d | @apergom |
| [#144](https://github.com/nenooodev/Apaniao/issues/144) | Propuesta final | Documentación | Baja | 0.5 d | @afriiProgramacion |
| [#148](https://github.com/nenooodev/Apaniao/issues/148) | proyecto intermodular | Documentación | Baja | 0.5 d | @afriiProgramacion |
| [#150](https://github.com/nenooodev/Apaniao/issues/150) | Documenta la estructura organizativa de Apañao | Documentación | Baja | 1.5 d | @nenooodev |

## Reglas de planificación

- Cada sprint dura una semana (viernes a jueves) y no se solapa con el siguiente.
- Un sprint se considera cerrado cuando se cumple su criterio medible y todas sus issues están en **Done**.
- La capacidad máxima es de 25 personas-día; si la estimación supera ese límite, se mueve al sprint siguiente la issue de menor prioridad.
- Prioridades: **Alta** = bloquea otros trabajos o el MVP; **Media** = necesaria para completar el MVP; **Baja** = documentación o mejora aplazable.
- Las issues duplicadas del backlog antiguo (#44–#49) se cerraron y no computan.

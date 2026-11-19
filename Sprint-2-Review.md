# Sprint Review - Sprint 2

## Información General

| Campo | Detalle |
|---|---|
| Fecha | 21/10/2026 |
| Hora | 17:15 |
| Participantes | Developers: Valentina Gaviria, Michael Sierra |

## Objetivo del Sprint

El objetivo del Sprint fue completar el backend de la gestión de materias y tarjetas: el listado de materias con el total de tarjetas y las pendientes de repaso, la creación de tarjetas manuales y el listado de las tarjetas de una materia.

Durante el Sprint se trabajó principalmente en los requerimientos funcionales **RQ-03**, **RQ-04** y **RQ-07**, sobre el backend en Quarkus y la base de datos PostgreSQL.

## Historias de Usuario Trabajadas

| Código | Nombre de la Historia | PHU | Estado | Responsable |
|---|---|---|---|---|
| [HU006](HU006) | Ver listado de materias | 3 | Completada | Michael Sierra |
| [HU007](HU007) | Ver total de tarjetas pendientes por materia | 3 | Completada | Michael Sierra |
| [HU008](HU008) | Crear tarjeta manual (pregunta/respuesta) | 2 | Completada | Valentina Gaviria |
| [HU011](HU011) | Ver listado de tarjetas de una materia | 2 | Completada | Valentina Gaviria |

> **Nota:** Las historias se completaron en el backend (API REST con Quarkus). La integración con la aplicación Android queda para los siguientes Sprints.

## Requerimientos Funcionales Relacionados

| Requerimiento | Descripción | Historia relacionada | Estado |
|---|---|---|---|
| RQ-03 | Permitir ver el listado de materias con el número total de tarjetas y cuántas están pendientes de repaso. | HU006, HU007 | Completado |
| RQ-04 | Permitir crear tarjetas manualmente con pregunta y respuesta dentro de una materia. | HU008 | Completado |
| RQ-07 | Permitir ver el listado completo de tarjetas de una materia. | HU011 | Completado |

## Funcionalidades Implementadas

### HU006 - Ver listado de materias

De acuerdo con el **RQ-03**, se desarrolló el listado de materias.

Se implementaron:
- Endpoint `GET /materias` en Quarkus.
- Listado ordenado por nombre, con id, nombre, descripción y color de cada materia.
- Pruebas de la historia desde Postman.

### HU007 - Ver total de tarjetas pendientes por materia

De acuerdo con el **RQ-03**, se desarrolló el conteo de tarjetas por materia.

Se implementaron:
- Total de tarjetas y tarjetas pendientes de repaso (nivel «Repasar») en cada materia del listado.
- Endpoint `GET /materias/{id}/pendientes` con el detalle de una materia, y error `404` cuando no existe.
- Pruebas desde Postman y validaciones de los datos en la base de datos local con pgAdmin.

### HU008 - Crear tarjeta manual (pregunta/respuesta)

De acuerdo con el **RQ-04**, se desarrolló la creación de tarjetas manuales.

Se implementaron:
- Endpoint `POST /materias/{materiaId}/tarjetas`.
- Validación de pregunta y respuesta obligatorias, con límites de 500 y 1000 caracteres (`400` si no se cumplen).
- Verificación de que la materia exista (`404` si no).
- Nivel de dominio inicial en «Repasar» y respuesta `201 Created` con la tarjeta creada.
- Pruebas automáticas de la historia.

### HU011 - Ver listado de tarjetas de una materia

De acuerdo con el **RQ-07**, se desarrolló el listado de tarjetas de una materia.

Se implementaron:
- Endpoint `GET /materias/{materiaId}/tarjetas`.
- Respuesta con el total y la lista de tarjetas (id, pregunta, respuesta y nivel de dominio), ordenadas por creación.
- Lista vacía cuando la materia no tiene tarjetas y error `404` si la materia no existe.
- Pruebas automáticas de la historia.

## Resumen de Avances Técnicos

### Backend
- Nuevos endpoints REST de materias y tarjetas, con el mismo estilo y las mismas respuestas de error que el resto del backend.
- Validaciones con Bean Validation y mensajes en español.
- Pruebas automáticas de HU008 y HU011 con Quarkus y RestAssured.

### Base de Datos
- Consultas por materia para calcular el total de tarjetas y las pendientes de repaso.
- Validación de los datos en la base de datos local con pgAdmin.
- Conexión mediante variables de entorno, sin exponer las credenciales.

### Control de Versiones
- Integración del trabajo de ambos sobre la última versión del backend, sin sobrescribir los cambios del compañero.

## Bloqueantes Presentados

Durante el Sprint no se reportaron bloqueantes en los Daily's. Como punto a tener en cuenta, el código de las historias se integró después de que el modelo de datos cambiara, por lo que fue necesario revisar la estructura actual antes de implementar.

## Cumplimiento del Sprint

| Métrica | Resultado |
|---|---|
| Historias planificadas | 4 |
| Historias completadas | 4 |
| HU006 | Completada |
| HU007 | Completada |
| HU008 | Completada |
| HU011 | Completada |
| Puntos de historia (PHU) planificados | 10 |
| Puntos de historia (PHU) completados | 10 |
| Porcentaje de cumplimiento de historias | 100% |

## Principales Logros del Sprint

- Se completó el listado de materias con el total de tarjetas y las pendientes de repaso.
- Se completó la creación de tarjetas manuales con sus validaciones.
- Se completó el listado de tarjetas por materia.
- Se agregaron pruebas automáticas a las historias del backend desarrolladas por Valentina.
- Se realizaron Daily's para el seguimiento del avance y los bloqueantes.


## Acciones para el Próximo Sprint

- Integrar los endpoints del backend con la aplicación Android.
- Implementar la edición y eliminación de tarjetas.
- Implementar la sesión de estudio y la selección de tarjetas vencidas.
- Agregar pruebas automáticas a las historias de Michael.
- Hacer commit y push al terminar cada historia.
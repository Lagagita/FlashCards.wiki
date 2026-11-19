# Sprint Review - Sprint 1

## Información General

| Campo | Detalle |
|---|---|
| Fecha | 17/10/2026 |
| Hora | 20:00 |
| Participantes | Developers: Valentina Gaviria, Michael Sierra |

## Objetivo del Sprint

El objetivo del Sprint fue construir la base técnica de FlashLearn y desarrollar las primeras historias de usuario del flujo principal del sistema: la creación de materias y la creación y el listado de flashcards.

Durante el Sprint se trabajó principalmente en los requerimientos funcionales **RQ-01**, **RQ-04** y **RQ-07**, configurando el proyecto backend en Quarkus y la conexión con la base de datos PostgreSQL ejecutada con Docker.

## Historias de Usuario Trabajadas

| Código | Nombre de la Historia | PHU | Estado | Responsable |
|---|---|---|---|---|
| HU001 | Crear Flashcard | 3 | Completada | Valentina Gaviria |
| HU002 | Listar Flashcard | 3 | Completada | Valentina Gaviria |
| HU003 | Crear materia | 2 | Completada | Michael Sierra |
| HU004 | Editar materia | 2 | Pendiente | Michael Sierra |

> **Nota:** Las historias se completaron en el backend (API REST con Quarkus). La integración con la aplicación Android queda para los siguientes Sprints.

## Requerimientos Funcionales Relacionados

| Requerimiento | Descripción | Historia relacionada | Estado |
|---|---|---|---|
| RQ-01 | Permitir crear y editar materias con nombre, descripción y color identificador. | HU003, HU004 | En desarrollo (creación completada) |
| RQ-04 | Permitir crear tarjetas manualmente con pregunta y respuesta dentro de una materia. | HU001 | Completado |
| RQ-07 | Permitir ver el listado de tarjetas que ha creado el estudiante. | HU002 | Completado |

## Funcionalidades Implementadas

### HU001 - Crear Flashcard

De acuerdo con el **RQ-04**, se desarrolló la creación de flashcards.

Se implementaron:
- Endpoint `POST /flashcards` en Quarkus.
- Validación de los campos de pregunta y respuesta.
- Persistencia en PostgreSQL ejecutado con Docker.
- Pruebas de la creación correcta con curl.

### HU002 - Listar Flashcard

De acuerdo con el **RQ-07**, se desarrolló el listado de flashcards.

Se implementaron:
- Endpoint `GET /flashcards` con filtro opcional por materia.
- Respuesta con las flashcards almacenadas en la base de datos.
- Pruebas del listado correcto con curl.

### HU003 - Crear materia

De acuerdo con el **RQ-01**, se desarrolló la creación de materias.

Se implementaron:
- Instalación y configuración del proyecto Quarkus.
- Endpoint de creación de materias en el backend, con el nombre como campo obligatorio y descripción y color opcionales.

## Resumen de Avances Técnicos

### Backend
- Creación del proyecto Quarkus (Java 21) y de su estructura inicial.
- Primeros endpoints REST (crear y listar flashcards, crear materia).
- Validaciones de los datos de entrada.

### Base de Datos
- Configuración de PostgreSQL con Docker para el desarrollo local.
- Creación automática de las tablas con Hibernate.
- Conexión mediante variables de entorno, sin exponer las credenciales.

### Control de Versiones
- Creación del repositorio del backend en GitHub.

## Bloqueantes Presentados

Durante el Sprint se presentaron algunos inconvenientes técnicos:

- Instalación de una versión de JDK que no correspondía (JDK 25 en lugar de la 21 LTS).
- Docker Desktop no iniciaba por la virtualización (fue necesario habilitar WSL y la plataforma de máquina virtual).
- Error de actualización de Maven en uno de los equipos, que se resolvió durante el Sprint.

## Cumplimiento del Sprint

| Métrica | Resultado |
|---|---|
| Historias planificadas | 4 |
| Historias completadas | 3 |
| HU001 | Completada |
| HU002 | Completada |
| HU003 | Completada |
| HU004 | Pendiente |
| Puntos de historia (PHU) planificados | 10 |
| Puntos de historia (PHU) completados | 8 |
| Porcentaje de cumplimiento de historias | 75% |

## Principales Logros del Sprint

- Se dejó configurada la base técnica del sistema: Quarkus y PostgreSQL con Docker.
- Se completó la creación de flashcards y su listado.
- Se completó la creación de materias.
- Se realizaron Daily's para el seguimiento del avance y los bloqueantes.

## Demostración

| Historia de Usuario | Desarrollador | Demostración |
|---|---|---|
| HU001 | Valentina Gaviria | VIDEO_HU001 |
| HU002 | Valentina Gaviria | VIDEO_HU002 |
| HU003 | Michael Sierra | VIDEO_HU003 |

## Acciones para el Próximo Sprint

- Completar la historia HU004 (editar materia).
- Ajustar el modelo de datos: la entidad Flashcard se reemplaza por las entidades Materia y Tarjeta relacionadas.
- Implementar el listado de materias con el total de tarjetas y pendientes, y la eliminación de materias con advertencia.
- Agregar pruebas automáticas a todas las historias del backend.
- Hacer commit y push de forma frecuente al repositorio.
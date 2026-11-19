# Sprint Review - Sprint 3

## Información General

| Campo | Detalle |
|---|---|
| Fecha | [fecha de la review] |
| Hora | [hora de la review] |
| Participantes | Developers: Valentina Gaviria, Michael Sierra |

## Objetivo del Sprint

El objetivo del Sprint fue completar la gestión de las tarjetas (editarlas y eliminarlas) y dar el primer paso del flujo de estudio: iniciar una sesión de estudio con selección automática de las tarjetas vencidas para repaso.

Durante el Sprint se trabajó principalmente en los requerimientos funcionales **RQ-05**, **RQ-06** y **RQ-10**, sobre el backend en Quarkus y la base de datos PostgreSQL.

## Historias de Usuario Trabajadas

| Código | Nombre de la Historia | PHU | Estado | Responsable |
|---|---|---|---|---|
| [HU009](HU009) | Editar tarjeta existente | 3 | [Completada / En desarrollo] | Michael Sierra |
| [HU010](HU010) | Eliminar tarjeta individual | 3 | [Completada / En desarrollo] | Michael Sierra |
| [HU012](HU012) | Iniciar sesión de estudio | 2 | [Completada / En desarrollo] | Valentina Gaviria |
| [HU013](HU013) | Selección automática de tarjetas vencidas para repaso | 2 | [Completada / En desarrollo] | Valentina Gaviria |

> **Nota:** Las historias se desarrollan en el backend (API REST con Quarkus). La integración con la aplicación Android queda para los siguientes Sprints.

## Requerimientos Funcionales Relacionados

| Requerimiento | Descripción | Historia relacionada | Estado |
|---|---|---|---|
| RQ-05 | Permitir editar la pregunta o la respuesta de una tarjeta existente. | HU009 | [Estado] |
| RQ-06 | Permitir eliminar tarjetas individuales desde el detalle de la materia. | HU010 | [Estado] |
| RQ-10 | Permitir iniciar una sesión de estudio y seleccionar automáticamente las tarjetas cuya fecha de próximo repaso ya venció. | HU012, HU013 | [Estado] |

## Funcionalidades Implementadas

### HU009 - Editar tarjeta existente

De acuerdo con el **RQ-05**, se desarrolló la edición de tarjetas.

Se implementaron:
- [Endpoint de edición de la tarjeta (pregunta y respuesta) en Quarkus.]
- [Validaciones de campos obligatorios y límites de largo, y error 404 si la tarjeta no existe.]
- [Pruebas de la historia desde Postman.]

### HU010 - Eliminar tarjeta individual

De acuerdo con el **RQ-06**, se desarrolló la eliminación de tarjetas.

Se implementaron:
- [Endpoint de eliminación de una tarjeta, con error 404 si no existe.]
- [Actualización del total de tarjetas de la materia tras eliminar.]
- [Pruebas de la historia desde Postman.]

### HU012 - Iniciar sesión de estudio

De acuerdo con el **RQ-10**, se desarrolló el inicio de la sesión de estudio.

Se implementaron:
- [Endpoint para iniciar una sesión de estudio de una materia.]
- [Aviso cuando la materia no tiene tarjetas.]
- [Pruebas automáticas de la historia.]

### HU013 - Selección automática de tarjetas vencidas para repaso

De acuerdo con el **RQ-10**, se desarrolló la selección de tarjetas para la sesión.

Se implementaron:
- [Fecha de próximo repaso en la entidad Tarjeta.]
- [Selección automática de las tarjetas cuya fecha de repaso ya venció.]
- [Materia completa en orden aleatorio cuando ninguna tarjeta está vencida.]
- [Pruebas automáticas de la historia.]

## Resumen de Avances Técnicos

### Backend
- [Nuevos endpoints REST para editar y eliminar tarjetas y para iniciar sesiones de estudio.]
- [Modificación de la entidad Tarjeta para guardar la fecha de próximo repaso.]
- [Validaciones y mensajes de error en español.]

### Base de Datos
- [Actualización del esquema con el nuevo campo de fecha de próximo repaso.]
- [Conexión mediante variables de entorno, sin exponer las credenciales.]

### Control de Versiones
- [Integración del trabajo de ambos sobre la última versión del backend, con commits y push por historia.]

## Bloqueantes Presentados

- [Describir los bloqueantes reportados en los Daily's. Si no hubo, escribir: "Durante el Sprint no se reportaron bloqueantes en los Daily's".]

## Cumplimiento del Sprint

| Métrica | Resultado |
|---|---|
| Historias planificadas | 4 |
| Historias completadas | [N] |
| HU009 | [Estado] |
| HU010 | [Estado] |
| HU012 | [Estado] |
| HU013 | [Estado] |
| Puntos de historia (PHU) planificados | 10 |
| Puntos de historia (PHU) completados | [N] |
| Porcentaje de cumplimiento de historias | [N]% |

## Principales Logros del Sprint

- [Se completó la edición de tarjetas.]
- [Se completó la eliminación de tarjetas.]
- [Se habilitó el inicio de la sesión de estudio con selección de tarjetas vencidas.]
- Se realizaron Daily's para el seguimiento del avance y los bloqueantes.

## Demostración

| Historia de Usuario | Desarrollador | Demostración |
|---|---|---|
| HU009 | Michael Sierra | VIDEO_HU009 |
| HU010 | Michael Sierra | VIDEO_HU010 |
| HU012 | Valentina Gaviria | VIDEO_HU012 |
| HU013 | Valentina Gaviria | VIDEO_HU013 |

## Acciones para el Próximo Sprint

- Implementar la animación flip, el marcado de tarjetas como «Aprendida» o «Repasar» y la actualización del próximo repaso.
- Integrar los endpoints del backend con la aplicación Android.
- Agregar pruebas automáticas a las historias que aún no las tengan.
- Hacer commit y push al terminar cada historia.
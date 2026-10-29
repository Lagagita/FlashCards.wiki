# Sprint 1 – Retrospectiva

## Objetivo del sprint
Construir la base funcional de FlashLearn: gestionar materias (crear, editar, eliminar con advertencia y cancelación, listar con total y pendientes de repaso) y tarjetas (crear, editar, eliminar y listar por materia), junto con el inicio de sesión de estudio, la animación flip y la persistencia de la información. En total eran 38 story points distribuidos en 4 semanas entre Valentina Gaviria y Michael Sierra.

## ¿Qué salió bien?
- Se definió y documentó el proyecto completo antes de programar: requerimientos funcionales (con actor y cómo), historias de usuario independientes en formato Como/Quiero/Para, Product Backlog y Sprint Backlog con story points.
- Se dejó funcionando el backend en Quarkus con PostgreSQL: el modelo Materia–Tarjeta, los endpoints de materias (crear, listar con totales y pendientes, eliminar con advertencia y confirmación) y los de tarjetas (crear y listar por materia).
- El código se mantuvo consistente entre ambos integrantes (mismo estilo de recursos, respuestas de error y nombres), lo que permitió integrar los cambios sin conflictos.
- La configuración quedó lista para despliegue: datos de conexión en variables de entorno, puerto configurable y Dockerfile para Render.
- La comunicación fue constante: los bloqueantes se reportaron y se resolvieron en el mismo sprint (por ejemplo, el error de Maven de Michael).
- Se hizo seguimiento diario en la wiki (Dayli's Sprint) con lo hecho, bloqueantes y próximos pasos.

## ¿Qué no salió bien?
- La preparación del entorno local tomó más tiempo del esperado: instalación de la versión correcta de JDK (se descargó la 25 en lugar de la 21 LTS) y Docker Desktop, que no iniciaba por la virtualización (WSL/Virtual Machine Platform).
- El modelo de datos cambió durante el sprint (de `Flashcard` con `materiaId` a las entidades `Materia` y `Tarjeta` relacionadas), lo que obligó a rehacer parte del trabajo ya hecho.
- Hubo un error de Maven en el equipo de un integrante que retrasó pruebas y avance.
- Las pruebas de algunas historias se hicieron de forma manual (Postman, curl) y no todas cuentan aún con pruebas automáticas.
- La estimación de la planeación inicial fue ajustada: el backlog se corrigió al notar que PHU* eran story points y no prioridad.
- El trabajo aún no se ha subido al repositorio de GitHub de forma continua (commits y push pendientes).

## Lecciones aprendidas
- Acordar el modelo de datos y los contratos de la API (rutas, entidades, respuestas) antes de empezar a programar evita rehacer código.
- Documentar los requisitos de instalación del entorno (JDK 21, Docker Desktop con WSL2, variables de entorno) ahorra horas a cada integrante.
- Aclarar desde el inicio el significado de cada columna del backlog (story points, prioridad, responsable) evita retrabajo en la documentación.
- Probar cada historia apenas se implementa, y no al final del sprint, permite detectar errores de forma temprana.
- Las historias pequeñas e independientes facilitan repartir el trabajo y avanzar en paralelo sin pisarse el código.

## Acciones de mejora
| Acción | Responsable | Cuándo |
|---|---|---|
| Definir y compartir el modelo de datos y los endpoints antes de iniciar cada sprint | Valentina Gaviria y Michael Sierra | Planeación del Sprint 2 |
| Escribir una guía corta de configuración del entorno en el README (JDK 21, Docker, variables de entorno, cómo correr y probar) | Valentina Gaviria | Inicio del Sprint 2 |
| Agregar pruebas automáticas a todas las historias del backend y correrlas antes de cada push | Valentina Gaviria y Michael Sierra | Durante el Sprint 2 |
| Hacer commit y push frecuente (al terminar cada historia) y revisar los cambios del compañero antes de integrar | Valentina Gaviria y Michael Sierra | Durante el Sprint 2 |
| Reportar los bloqueantes el mismo día en el Dayli's Sprint para resolverlos entre ambos | Valentina Gaviria y Michael Sierra | Diario |
| Revisar juntos la estimación en story points al planear, tomando como referencia lo que tardó el Sprint 1 | Valentina Gaviria y Michael Sierra | Planeación del Sprint 2 |

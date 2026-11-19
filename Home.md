# FlashLearn

> Aplicación móvil Android para **crear, organizar y estudiar tarjetas de aprendizaje (flashcards)**, con apoyo de inteligencia artificial para generar contenido de estudio.

---

## Descripción

FlashLearn permite a los estudiantes organizar su estudio por **materias**, crear **tarjetas** de pregunta y respuesta, editarlas y eliminarlas, y repasarlas en **sesiones de estudio** donde primero se ve la pregunta y luego se revela la respuesta con una animación tipo flip.

Cada tarjeta se marca como **"Aprendida"** o **"Repasar"**, de modo que las próximas sesiones se enfocan en lo que el estudiante aún no domina. La aplicación también ofrece búsqueda de tarjetas por materia y estadísticas de progreso (tarjetas estudiadas y porcentaje aprendido).

Como apoyo adicional, el estudiante puede **generar tarjetas automáticamente con IA (Gemini)** indicando un tema, una cantidad y un nivel de dificultad, y aprobar o descartar cada una antes de guardarla.

---

## Alcance

**Incluye**
- Gestión de materias (crear, editar, eliminar con advertencia, listar con progreso).
- Gestión de tarjetas (crear, editar, eliminar, listar por materia).
- Sesión de estudio con selección de tarjetas vencidas y animación flip.
- Marcado de dominio ("Aprendida" / "Repasar") y registro del historial de estudio.
- Generación de tarjetas con IA y revisión antes de guardarlas.
- Estadísticas de progreso por materia y persistencia de la información.

**No incluye**
- Sincronización entre múltiples dispositivos.
- Colaboración en tiempo real entre usuarios.
- Versiones para plataformas distintas a Android.

---

## Tecnologías

| Capa | Tecnología |
|---|---|
| App móvil | Android, Kotlin, Jetpack Compose, Material 3 |
| Base de datos local | Room |
| Backend (API REST) | Quarkus (Java 21) |
| Base de datos del servidor | PostgreSQL |
| Inteligencia artificial | Gemini API |
| Despliegue | Docker / Render |
| Gestión del proyecto | Scrum, GitHub Wiki |

---

## Integrantes

| Integrante | Correo | Rol |
|---|---|---|
| Giovanny Alexander Briceño | gbricenor@ucentral.edu.co | Supervisor |
| Valentina Gaviria | vgaviriav@ucentral.edu.co | Desarrolladora |
| Michael Sierra | msierram3@ucentral.edu.co | Desarrollador |

---

## Documentación

| Sección | Contenido |
|---|---|
| **Modelo Conceptual** | [Enunciado del Proyecto](Enunciado-del-Proyecto) · [Modelo Conceptual](Modelo-Conceptual) |
| **Análisis** | [Requerimientos](Requerimientos) · [Historias de Usuario](Historias-de-Usuario) · [Backlog](Backlog) |

---

## Desarrollo por Sprint

| Sprint | Duración | Estado | Backlog | Daily's | Retrospectiva | Review |
|---|---|---|---|---|---|---|
| **Sprint #1** | 2 semanas | Finalizado | [Backlog](Sprint-1-Backlog) | [Daily's](Sprint-1-Dailys) | [Retrospectiva](Sprint-1-Retrospectiva) | [Review](Sprint-1-Review) |
| **Sprint #2** | 2 | Finalizado | [Backlog](Sprint-2-Backlog) | [Daily's](Sprint-2-Dailys) | [Retrospectiva](Sprint-2-Retrospectiva) | [Review](Sprint-2-Review) |
| **Sprint #3** | 2 | Finalizado | [Backlog](Sprint-3-Backlog) | [Daily's](Sprint-3-Dailys) | [Retrospectiva](Sprint-3-Retrospectiva) | [Review](Sprint-3-Review) |

---

## Avance del producto

| Módulo | Historias | Estado |
|---|---|---|
| Materias | HU001 – HU007 |  Backend implementado |
| Tarjetas | HU008 – HU011 |  Backend implementado |
| Sesión de estudio | HU012 – HU014 |  En desarrollo |
| Generación con IA | HU016 – HU019 |  Planeado |
| Progreso e historial | HU020 – HU030 |  Planeado |
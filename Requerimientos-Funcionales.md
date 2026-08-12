# Requerimientos Funcionales

Los requerimientos funcionales definen las funcionalidades y comportamientos que debe cumplir **FlashLearn** para satisfacer las necesidades del estudiante y alcanzar los objetivos establecidos para el proyecto.

Cada requerimiento se identifica mediante un código único (RF) y especifica el actor responsable de interactuar con la funcionalidad.

## Actores

| Actor | Descripción |
|---|---|
| **Estudiante** | Usuario principal de la aplicación, encargado de gestionar sus mazos, tarjetas y sesiones de estudio, además de utilizar las funcionalidades de inteligencia artificial. |
| **Sistema** | Componente encargado de ejecutar procesos automáticos como el registro del historial, actualización del algoritmo SM-2, almacenamiento en caché y validaciones. |

---

# Requerimientos funcionales

| ID | Actor | Requerimiento |
|---|---|---|
| **RF01** | Estudiante | El sistema debe permitir al **estudiante** crear un mazo ingresando un título, una descripción opcional y seleccionando un color identificador, guardándolo en la base de datos local (Room). |
| **RF02** | Estudiante | El sistema debe permitir al **estudiante** visualizar la lista de todos sus mazos, mostrando por cada uno el número total de tarjetas y el número de tarjetas pendientes de repaso, actualizados en tiempo real. |
| **RF03** | Estudiante | El sistema debe permitir al **estudiante** eliminar un mazo, eliminando en cascada todas las tarjetas asociadas a él. |
| **RF04** | Estudiante | El sistema debe permitir al **estudiante** crear tarjetas manualmente dentro de un mazo, ingresando el texto de la pregunta y el texto de la respuesta. |
| **RF05** | Estudiante | El sistema debe permitir al **estudiante** eliminar tarjetas individuales desde el detalle de un mazo. |
| **RF06** | Estudiante | El sistema debe permitir al **estudiante** iniciar una sesión de estudio, en la cual el sistema selecciona automáticamente las tarjetas cuya fecha de repaso (nextReviewAt) ya venció. Si ninguna tarjeta está vencida, presenta el mazo completo en orden aleatorio. |
| **RF07** | Estudiante | El sistema debe permitir al **estudiante**, durante la sesión de estudio, voltear cada tarjeta mediante una animación flip para revelar la respuesta antes de calificarla. |
| **RF08** | Estudiante | El sistema debe permitir al **estudiante** calificar su nivel de recuerdo de cada tarjeta en una de cuatro categorías: De nuevo, Difícil, Bien, Fácil. Con base en esta calificación, el sistema recalcula automáticamente el próximo intervalo de repaso mediante el algoritmo **SM-2**. |
| **RF09** | Sistema | El **sistema** debe registrar automáticamente cada respuesta del estudiante, incluyendo el resultado y el tiempo empleado, en un historial de estudio (StudyLog), sin intervención manual del usuario, para utilizarlo como insumo de las recomendaciones de IA. |
| **RF10** | Estudiante | El sistema debe mostrar al **estudiante**, al finalizar una sesión de estudio, un resumen con el porcentaje de aciertos y el número de tarjetas correctas sobre el total repasado. |
| **RF11** | Estudiante | El sistema debe permitir al **estudiante** generar tarjetas automáticamente mediante IA (Gemini), ingresando un tema, una cantidad deseada entre **3 y 15 tarjetas** y un nivel de dificultad (básico, intermedio o avanzado). El sistema envía esta información a la API de Gemini y recibe un conjunto de pares pregunta-respuesta. |
| **RF12** | Estudiante | El sistema debe permitir al **estudiante** revisar las tarjetas generadas por IA antes de guardarlas, pudiendo seleccionar o descartar cada una individualmente. Solo las tarjetas aprobadas se almacenan en el mazo. |
| **RF13** | Estudiante | El sistema debe permitir al **estudiante**, desde el modo estudio, solicitar una explicación ampliada de la respuesta actual. El sistema envía la pregunta y respuesta a Gemini y muestra la explicación generada. |
| **RF14** | Sistema | El **sistema** debe almacenar en caché local la explicación generada por IA para cada tarjeta, de modo que, si el estudiante vuelve a solicitarla, no se realice una nueva llamada a la API. |
| **RF15** | Estudiante | El sistema debe permitir al **estudiante** acceder a un chat de **Tutor IA** contextualizado al tema del mazo activo, donde puede escribir preguntas y recibir respuestas generadas por Gemini manteniendo el contexto de los últimos mensajes de la conversación. |
| **RF16** | Estudiante | El sistema debe permitir al **estudiante** generar un examen de opción múltiple a partir de las tarjetas de un mazo, especificando el número de preguntas entre **5 y 20**. El sistema envía las tarjetas a Gemini, que devuelve preguntas con cuatro opciones, una respuesta correcta y una explicación por pregunta. |
| **RF17** | Estudiante | El sistema debe permitir al **estudiante** responder cada pregunta del examen de forma secuencial, mostrando retroalimentación inmediata (correcto/incorrecto y explicación) tras cada respuesta. |
| **RF18** | Estudiante | El sistema debe mostrar al **estudiante**, al finalizar el examen, el puntaje total obtenido (porcentaje de aciertos) junto con un mensaje de recomendación según el desempeño alcanzado. |
| **RF19** | Estudiante | El sistema debe permitir al **estudiante** solicitar recomendaciones personalizadas de estudio. El sistema envía a Gemini las estadísticas reales del historial de estudio, incluyendo aciertos, fallos y tarjetas pendientes, y presenta las recomendaciones generadas en la pantalla del mazo. |
| **RF20** | Sistema | El **sistema** debe validar la disponibilidad de conexión a internet y de la API Key de Gemini antes de ejecutar cualquier función de IA, mostrando al estudiante un mensaje de error claro si alguna de las dos condiciones no se cumple. |
| **RF21** | Estudiante | El sistema debe permitir al **estudiante** utilizar todas las funciones de gestión y estudio de mazos y tarjetas sin conexión a internet, ya que dicho contenido se almacena y consulta localmente mediante **Room/SQLite**. |

---

# Clasificación de los requerimientos

Para facilitar la comprensión del sistema, los requerimientos pueden agruparse de acuerdo con la funcionalidad a la que pertenecen.

## Gestión de mazos y tarjetas

**RF01** — Crear mazo.
**RF02** — Visualizar mazos.
**RF03** — Eliminar mazo.
**RF04** — Crear tarjetas.
**RF05** — Eliminar tarjetas.

## Sistema de estudio y repetición espaciada

**RF06** — Iniciar sesión de estudio.
**RF07** — Voltear tarjetas.
**RF08** — Calificar nivel de recuerdo y aplicar SM-2.
**RF09** — Registrar historial de estudio.
**RF10** — Mostrar resumen de sesión.

## Inteligencia artificial

**RF11** — Generación automática de tarjetas.
**RF12** — Revisión de tarjetas generadas por IA.
**RF13** — Explicaciones ampliadas.
**RF14** — Caché de explicaciones.
**RF15** — Tutor IA conversacional.
**RF19** — Recomendaciones personalizadas.
**RF20** — Validación de conexión y API Key.

## Sistema de exámenes

**RF16** — Generación de exámenes.
**RF17** — Resolución y retroalimentación inmediata.
**RF18** — Resultado y recomendación final.

## Funcionamiento sin conexión

**RF21** — Gestión y estudio offline mediante Room/SQLite.

---

# Relación con la arquitectura

Los requerimientos funcionales se implementarán utilizando los componentes tecnológicos definidos para FlashLearn:

| Funcionalidad | Tecnología / componente |
|---|---|
| Gestión de datos locales | **Room / SQLite** |
| Interfaz de usuario | **Jetpack Compose** |
| Diseño visual | **Material Design 3** |
| Arquitectura | **MVVM** |
| Algoritmo de repetición | **SM-2** |
| Comunicación con IA | **Retrofit + Google Gemini API** |
| Caché local | **Room / SQLite** |
| Historial de estudio | **Room / SQLite (StudyLog)** |
| Estado de la interfaz | **ViewModel** |

---

# Resumen de requerimientos

| Categoría | Requerimientos | Cantidad |
|---|---|---:|
| Mazos y tarjetas | RF01 – RF05 | **5** |
| Estudio y SM-2 | RF06 – RF10 | **5** |
| Inteligencia artificial | RF11 – RF15, RF19 – RF20 | **7** |
| Exámenes | RF16 – RF18 | **3** |
| Funcionamiento offline | RF21 | **1** |
| **Total** | **RF01 – RF21** | **21** |

---

## Navegación

[ Volver al inicio](Home)
[ Introducción](Introduccion)
[ Historias de usuario](Historias-de-Usuario)
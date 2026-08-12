# Introducción
En la actualidad, el aprendizaje de grandes volúmenes de información (ya sea vocabulario de un idioma, terminología médica conceptosd históricos o formulas técnicas) sigue siendo uno de los mayores retos que enfrentan los estudiantes en cualquier nivel educativo. Las técnicas de memorización tradicionales, como la relectura pasiva o el subrayado de textos, han demostrado ser poco eficientes frente a métodos respaldados por la ciencia cognitiva, como la recuperación activa y la repetición espaciada, los cuales optimizan la retención a largo plazo al ajustar la frecuencia de repaso según qué tan bien se recuerda cada concepto.

Paralelamente, el auge de los modelos de inteligencia artificial generativa ha abierto nuevas posibilidades para transformar la manera en que las personas estudian. Herramientas como Google Gemini permiten automatizar tareas que antes consumían tiempo valioso del estudiante (como la elaboración de preguntas de calidad o la búsqueda de explicaciones claras) y ofrecer, además, un acompañamiento personalizado que se adapta al desempeño real de cada usuario.

En este contexto surge FlashLearn, una aplicación móvil nativa para Android que integra el método de flashcards (tarjetas de pregunta y respuesta) con un algoritmo de repetición espaciada (SM-2) y con funcionalidades de inteligencia artificial impulsadas por Gemini. El propósito de la aplicación es ofrecer a los estudiantes una herramienta que no solo organice y presente su material de estudio, sino que participe activamente en el proceso de aprendizaje: generando tarjetas a partir de un tema, explicando respuestas cuando surgen dudas, actuando como tutor conversacional, evaluando el conocimiento mediante exámenes generados dinámicamente y recomendando ajustes de hábito de estudio basados en datos reales de desempeño.

El presente documento describe el desarrollo de FlashLearn, abordando su descripción general, los requerimientos funcionales que definen su comportamiento, la arquitectura técnica empleada (Kotlin, Jetpack Compose, Room y Retrofit bajo el patrón MVVM) y las decisiones de diseño orientadas a ofrecer una experiencia moderna, minimalista y centrada en el estudiante.


---

# Objetivo general

Desarrollar una aplicación móvil nativa para Android, denominada FlashLearn, que permita a los estudiantes crear, organizar y estudiar tarjetas de memorización (flashcards) mediante una interfaz moderna e intuitiva, integrando un algoritmo de repetición espaciada y funcionalidades de inteligencia artificial (Google Gemini) que optimicen el proceso de aprendizaje.

---

# Objetivos específicos

	1. Diseñar e implementar un sistema de gestión de mazos y tarjetas de estudio (creación, organización y eliminación) con persistencia local mediante Room, garantizando su disponibilidad sin conexión a internet.
	2.	Implementar un algoritmo de repetición espaciada (SM-2) que programe automáticamente la frecuencia de repaso de cada tarjeta en función del nivel de recuerdo reportado por el estudiante.
	3.	Integrar la API de Gemini para la generación automática de tarjetas de pregunta-respuesta a partir de un tema definido por el usuario, permitiendo control sobre la cantidad y el nivel de dificultad del contenido generado.
	4.	Desarrollar un módulo de explicación asistida por IA que amplíe y clarifique las respuestas de las tarjetas cuando el estudiante lo solicite, con almacenamiento en caché para optimizar el uso de la API.
	5.	Construir un módulo de Tutor IA conversacional, contextualizado al tema del mazo activo, que mantenga memoria de la conversación para brindar continuidad en las respuestas.
	6.	Implementar un generador de exámenes de opción múltiple a partir del contenido de un mazo, con retroalimentación inmediata y calificación final del desempeño del estudiante.
	7.	Diseñar un módulo de recomendaciones personalizadas que analice el historial real de estudio del usuario (aciertos, fallos, tarjetas pendientes) y genere sugerencias concretas para optimizar sus hábitos de repaso.
	8.	Aplicar una arquitectura de software basada en el patrón MVVM, con separación de capas (datos, dominio, presentación), que facilite el mantenimiento y la extensión futura de la aplicación.
	9.	Diseñar una interfaz de usuario moderna y minimalista, basada en Material Design 3, con soporte de tema claro/oscuro y color dinámico, que ofrezca una experiencia de usuario intuitiva.

---

# Alcance del proyecto

## Alcance funcional

El proyecto comprende el desarrollo de una aplicación móvil Android que permitirá:

- Crear, visualizar y eliminar mazos temáticos de estudio.
- Crear y eliminar tarjetas de pregunta-respuesta manualmente dentro de un mazo.
- Estudiar tarjetas mediante un modo de repaso basado en el algoritmo de repetición espaciada SM-2.
- Calificar el nivel de recuerdo de cada tarjeta mediante cuatro categorías.
- Generar tarjetas automáticamente mediante Google Gemini.
- Revisar y seleccionar las tarjetas generadas por IA antes de almacenarlas.
- Obtener explicaciones ampliadas de las respuestas mediante inteligencia artificial.
- Utilizar caché local para optimizar las consultas de explicaciones realizadas a la IA.
- Interactuar con un Tutor IA conversacional contextualizado al tema de estudio.
- Generar y responder exámenes de opción múltiple creados dinámicamente a partir del contenido del usuario.
- Recibir retroalimentación y una calificación final después de realizar un examen.
- Recibir recomendaciones personalizadas de estudio basadas en el historial real de desempeño.
- Utilizar la aplicación sin conexión a internet para todas aquellas funcionalidades que no dependan de servicios de inteligencia artificial.

---

# Alcance técnico

| Elemento | Especificación |
|---|---|
| **Plataforma** | Android nativo |
| **Versión mínima** | API 26 — Android 8.0 |
| **Lenguaje** | Kotlin |
| **Interfaz** | Jetpack Compose |
| **Diseño** | Material Design 3 |
| **Arquitectura** | MVVM |
| **Persistencia local** | Room / SQLite |
| **Comunicación API** | Retrofit |
| **Inteligencia artificial** | Google Gemini |
| **Entrega** | Código fuente del proyecto Android Studio |
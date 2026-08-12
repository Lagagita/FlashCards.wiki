Home

# 📚 FlashCards — Sistema de estudio mediante tarjetas

## 1. Introducción

**FlashCards** es una aplicación móvil orientada al aprendizaje y repaso de diferentes temas mediante el uso de tarjetas didácticas digitales (flashcards).

El sistema permite a los usuarios crear, organizar y estudiar tarjetas que contienen una pregunta o concepto en la parte frontal y su respectiva respuesta o explicación en la parte posterior.

La aplicación busca facilitar el aprendizaje activo mediante sesiones de estudio rápidas, organizadas y accesibles desde dispositivos móviles.

El proyecto contará con un **frontend móvil**, encargado de la interacción con el usuario, y un **backend**, encargado de gestionar la información de usuarios, mazos y tarjetas.

### Objetivo

Desarrollar una aplicación móvil sencilla, moderna e intuitiva que permita crear y utilizar tarjetas de estudio digitales para mejorar la retención y el repaso de información.

### Alcance

La primera versión del sistema permitirá:

Registrar y gestionar usuarios.
Crear, editar y eliminar mazos de estudio.
Crear, editar y eliminar tarjetas.
Organizar tarjetas dentro de diferentes mazos.
Realizar sesiones de estudio.
Mostrar las respuestas de las tarjetas después de intentar responder.
Registrar el progreso básico del usuario.
Consultar los mazos creados y disponibles.

---

# 2. Requerimientos funcionales

Los requerimientos funcionales describen las funcionalidades que debe proporcionar el sistema para cumplir con los objetivos establecidos.

## RF-01 — Registro de usuario

El sistema deberá permitir que un usuario cree una cuenta proporcionando la información necesaria para su registro.

**Prioridad:** Alta

---

## RF-02 — Inicio de sesión

El sistema deberá permitir a los usuarios registrados iniciar sesión mediante sus credenciales.

**Prioridad:** Alta

---

## RF-03 — Gestión del perfil

El sistema deberá permitir al usuario consultar y modificar la información básica de su perfil.

**Prioridad:** Media

---

## RF-04 — Crear mazo de estudio

El sistema deberá permitir al usuario crear un nuevo mazo proporcionando como mínimo un nombre y una descripción.

**Prioridad:** Alta

---

## RF-05 — Editar mazo

El sistema deberá permitir al usuario modificar la información de los mazos que haya creado.

**Prioridad:** Media

---

## RF-06 — Eliminar mazo

El sistema deberá permitir al usuario eliminar un mazo de estudio y sus tarjetas asociadas, solicitando confirmación antes de realizar la acción.

**Prioridad:** Media

---

## RF-07 — Crear tarjeta

El sistema deberá permitir crear tarjetas dentro de un mazo, incluyendo como mínimo:

Pregunta o concepto.
Respuesta o explicación.

**Prioridad:** Alta

---

## RF-08 — Editar tarjeta

El sistema deberá permitir modificar el contenido de las tarjetas creadas por el usuario.

**Prioridad:** Alta

---

## RF-09 — Eliminar tarjeta

El sistema deberá permitir eliminar una tarjeta de un mazo, solicitando confirmación antes de realizar la eliminación.

**Prioridad:** Media

---

## RF-10 — Visualizar mazos

El sistema deberá mostrar al usuario los mazos disponibles, indicando información básica como:

Nombre del mazo.
Descripción.
Número de tarjetas.
Progreso de estudio.

**Prioridad:** Alta

---

## RF-11 — Iniciar sesión de estudio

El sistema deberá permitir al usuario iniciar una sesión de estudio seleccionando uno de sus mazos.

**Prioridad:** Alta

---

## RF-12 — Mostrar tarjetas

Durante una sesión de estudio, el sistema deberá mostrar una tarjeta a la vez, presentando inicialmente la pregunta o concepto.

**Prioridad:** Alta

---

## RF-13 — Mostrar respuesta

El sistema deberá permitir al usuario revelar la respuesta correspondiente a la tarjeta actual.

**Prioridad:** Alta

---

## RF-14 — Registrar resultado

El sistema deberá permitir al usuario indicar si conocía o no la respuesta presentada y registrar dicho resultado.

**Prioridad:** Alta

---

## RF-15 — Registrar progreso

El sistema deberá almacenar el progreso obtenido durante las sesiones de estudio para permitir al usuario consultar su avance.

**Prioridad:** Media

---

## RF-16 — Consultar estadísticas

El sistema deberá permitir al usuario consultar estadísticas básicas relacionadas con su actividad de estudio, como:

Tarjetas estudiadas.
Respuestas correctas.
Respuestas incorrectas.
Progreso por mazo.

**Prioridad:** Media

---

## RF-17 — Persistencia de información

El sistema deberá almacenar de forma persistente la información relacionada con:

Usuarios.
Mazos.
Tarjetas.
Sesiones de estudio.
Resultados.
Progreso.

**Prioridad:** Alta

---

## RF-18 — Comunicación con el backend

El frontend deberá comunicarse con el backend mediante una API para consultar, crear, actualizar y eliminar la información correspondiente.

**Prioridad:** Alta

---

# 3. Resumen de funcionalidades

| Código | Requerimiento | Prioridad |
|---|---|---|
| RF-01 | Registro de usuario | Alta |
| RF-02 | Inicio de sesión | Alta |
| RF-03 | Gestión del perfil | Media |
| RF-04 | Crear mazo | Alta |
| RF-05 | Editar mazo | Media |
| RF-06 | Eliminar mazo | Media |
| RF-07 | Crear tarjeta | Alta |
| RF-08 | Editar tarjeta | Alta |
| RF-09 | Eliminar tarjeta | Media |
| RF-10 | Visualizar mazos | Alta |
| RF-11 | Iniciar sesión de estudio | Alta |
| RF-12 | Mostrar tarjetas | Alta |
| RF-13 | Mostrar respuesta | Alta |
| RF-14 | Registrar resultado | Alta |
| RF-15 | Registrar progreso | Media |
| RF-16 | Consultar estadísticas | Media |
| RF-17 | Persistencia de información | Alta |
| RF-18 | Comunicación con backend | Alta |

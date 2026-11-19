# Modelo Conceptual

Este modelo representa las entidades principales de **FlashLearn**, sus atributos y cómo se relacionan entre sí.

---

## Diagrama de clases

```mermaid
classDiagram
    direction LR

    class Materia {
        +Long id
        +String nombre
        +String descripcion
        +String color
    }

    class Tarjeta {
        +Long id
        +String pregunta
        +String respuesta
        +NivelDominio nivelDominio
        +Date proximoRepaso
    }

    class NivelDominio {
        <<enumeration>>
        REPASAR
        APRENDIDA
    }

    class SesionEstudio {
        +Long id
        +DateTime fechaInicio
        +DateTime fechaFin
        +int tarjetasRepasadas
        +int tarjetasCorrectas
        +double porcentajeAciertos
    }

    class RegistroEstudio {
        +Long id
        +boolean correcta
        +int tiempoSegundos
        +DateTime fecha
    }

    Materia "1" --> "0..*" Tarjeta : contiene
    Tarjeta --> NivelDominio : tiene
    Materia "1" --> "0..*" SesionEstudio : se estudia en
    SesionEstudio "1" --> "1..*" RegistroEstudio : registra
    Tarjeta "1" --> "0..*" RegistroEstudio : es respondida en
```

---

## Entidades

| Entidad | Descripción | Estado |
|---|---|---|
| **Materia** | Tema de estudio creado por el estudiante. Agrupa tarjetas y se identifica con un nombre, una descripción opcional y un color. | ✅ Implementada |
| **Tarjeta** | Par pregunta/respuesta que pertenece a una materia. Guarda su nivel de dominio y la fecha del próximo repaso. | ✅ Implementada (sin `proximoRepaso`) |
| **NivelDominio** | Estado de una tarjeta: `REPASAR` (pendiente, valor inicial) o `APRENDIDA`. | ✅ Implementada |
| **SesionEstudio** | Repaso de las tarjetas de una materia. Al finalizar muestra el porcentaje de aciertos y las tarjetas correctas sobre el total. | ⏳ Planeada |
| **RegistroEstudio** | Historial automático de cada respuesta dada en una sesión: si fue correcta y el tiempo empleado. | ⏳ Planeada |

---

## 🔗 Relaciones

| Relación | Cardinalidad | Regla |
|---|---|---|
| Materia – Tarjeta | 1 a muchos | Una tarjeta pertenece siempre a una sola materia. Al eliminar la materia (con confirmación) se eliminan sus tarjetas en cascada. |
|
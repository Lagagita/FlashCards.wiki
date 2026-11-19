# Historias de Usuario

Cada historia describe una necesidad independiente del estudiante, en formato **Como / Quiero / Para**. El código HU es el mismo que se usa en el [Backlog](Backlog) y en los sprints.

**Total:** 17 requerimientos → 30 historias de usuario

---

## Gestión de materias

| Código | RQ | Como | Quiero | Para | Responsable |
|---|---|---|---|---|---|
| HU001 | RQ-01 | Estudiante | Crear una materia indicando su nombre, una descripción opcional y un color identificador | Poder organizar mis temas de estudio y diferenciarlos visualmente en mi listado | Valentina Gaviria |
| HU002 | RQ-01 | Estudiante | Editar el nombre, la descripción o el color de una materia ya creada | Corregir errores o cambiar de opinión sobre cómo organizo mi estudio sin tener que eliminarla y volver a crearla | Valentina Gaviria |
| HU003 | RQ-02 | Estudiante | Eliminar una materia que ya no voy a seguir estudiando | Mantener organizadas las materias | Michael Sierra |
| HU004 | RQ-02 | Estudiante | Recibir un popup como advertencia si la materia a eliminar cuenta con tarjetas asociadas | Tener en cuenta que las tarjetas también se eliminarán | Michael Sierra |
| HU005 | RQ-02 | Estudiante | Poder cancelar la eliminación de una materia | Evitar perder información de la materia | Michael Sierra |
| HU006 | RQ-03 | Estudiante | Ver el listado de todas mis materias | Tener una vista general de los temas que estoy estudiando | Valentina Gaviria |
| HU007 | RQ-03 | Estudiante | Ver, por cada materia, el número total de tarjetas y cuántas tengo pendientes de repaso | Decidir rápidamente por dónde empezar a estudiar | Valentina Gaviria |

## Gestión de tarjetas

| Código | RQ | Como | Quiero | Para | Responsable |
|---|---|---|---|---|---|
| HU008 | RQ-04 | Estudiante | Crear tarjetas de estudio ingresando el texto de la pregunta y el texto de la respuesta dentro de una materia | Construir manualmente mi banco de contenido de estudio cuando no quiera o no pueda usar la generación por IA | Valentina Gaviria |
| HU009 | RQ-05 | Estudiante | Editar la pregunta o la respuesta de una tarjeta existente | Corregir errores o mejorar la redacción sin tener que borrarla y volver a crearla | Valentina Gaviria |
| HU010 | RQ-06 | Estudiante | Eliminar una tarjeta individual desde el detalle de la materia a la que pertenece | Deshacerme de tarjetas obsoletas o duplicadas y mantener mi contenido de estudio limpio y relevante | Michael Sierra |
| HU011 | RQ-07 | Estudiante | Ver, dentro de una materia, el listado completo de tarjetas que he creado | Tener claridad de cuánto contenido tengo disponible antes de iniciar una sesión de estudio | Valentina Gaviria |
| HU023 | RQ-13 | Estudiante | Buscar tarjetas filtrando por materia | Encontrar rápidamente el contenido que quiero repasar sin revisar listados largos manualmente | Valentina Gaviria |

## Sesión de estudio

| Código | RQ | Como | Quiero | Para | Responsable |
|---|---|---|---|---|---|
| HU012 | RQ-10 | Estudiante | Iniciar una sesión de estudio | Repasar las tarjetas disponibles de una materia | Michael Sierra |
| HU013 | RQ-10 | Estudiante | Que al iniciar una sesión de estudio se seleccionen automáticamente las tarjetas cuya fecha de próximo repaso ya haya vencido | Repasar primero el contenido que tengo pendiente | Michael Sierra |
| HU014 | RQ-11 | Estudiante | Que se muestre primero solo la pregunta de cada tarjeta y poder revelar la respuesta con una acción explícita (tocar la tarjeta, con animación tipo flip) | Pensar mi propia respuesta antes de compararla con la correcta | Valentina Gaviria |
| HU020 | RQ-12 | Estudiante | Marcar una tarjeta como "Aprendida" después de revisar su respuesta | Indicar que ya domino el contenido y reducir su prioridad en futuras sesiones de estudio | Michael Sierra |
| HU021 | RQ-12 | Estudiante | Marcar una tarjeta como "Repasar" después de revisar su respuesta | Indicar que aún no domino el contenido y darle prioridad en futuras sesiones de estudio | Michael Sierra |
| HU022 | RQ-12 | Estudiante | Que el sistema actualice el próximo repaso de una tarjeta según si la marco como "Aprendida" o "Repasar" | Que las futuras sesiones de estudio se enfoquen en las tarjetas que necesito reforzar | Michael Sierra |
| HU024 | RQ-14 | Estudiante | Finalizar una sesión de estudio | Conocer los resultados obtenidos durante el repaso | Michael Sierra |
| HU025 | RQ-14 | Estudiante | Visualizar el porcentaje de aciertos al finalizar una sesión de estudio | Conocer qué tan bien me fue durante el repaso | Michael Sierra |
| HU026 | RQ-14 | Estudiante | Visualizar el número de tarjetas respondidas correctamente sobre el total de tarjetas repasadas | Conocer de forma clara mi desempeño en la sesión | Michael Sierra |

## Generación de tarjetas con IA

| Código | RQ | Como | Quiero | Para | Responsable |
|---|---|---|---|---|---|
| HU016 | RQ-08 | Estudiante | Ingresar el tema sobre el cual deseo generar las tarjetas | Obtener contenido de estudio relacionado con ese tema | Michael Sierra |
| HU017 | RQ-08 | Estudiante | Seleccionar la cantidad de tarjetas que deseo generar entre 3 y 15 | Adaptar la cantidad de contenido a mis necesidades de estudio | Michael Sierra |
| HU018 | RQ-08 | Estudiante | Seleccionar un nivel de dificultad entre básico, intermedio y avanzado | Adaptar las tarjetas a mi nivel de conocimiento | Michael Sierra |
| HU019 | RQ-09 | Estudiante | Revisar las tarjetas generadas por IA y aprobar o descartar cada una individualmente antes de guardarlas | Asegurarme de que solo el contenido que realmente me sirve quede almacenado en mi materia | Valentina Gaviria |

## Progreso e historial

| Código | RQ | Como | Quiero | Para | Responsable |
|---|---|---|---|---|---|
| HU027 | RQ-15 | Estudiante | Ver, por cada materia, cuántas tarjetas he estudiado en total | Saber qué tan preparado estoy antes de un examen | Valentina Gaviria |
| HU028 | RQ-15 | Estudiante | Ver qué porcentaje tengo marcado como "Aprendida" | Saber qué tan preparado estoy antes de un examen | Valentina Gaviria |
| HU029 | RQ-16 | Estudiante | Que el sistema registre automáticamente cada respuesta que doy durante una sesión de estudio | Mantener un historial de mi actividad sin tener que registrar la información manualmente | Michael Sierra |
| HU030 | RQ-16 | Estudiante | Que el sistema registre si mi respuesta fue correcta o incorrecta | Conservar información sobre mi desempeño en cada tarjeta | Michael Sierra |

## Persistencia

| Código | RQ | Como | Quiero | Para | Responsable |
|---|---|---|---|---|---|
| HU015 | RQ-17 | Estudiante | Que toda mi información (materias, tarjetas y progreso) se guarde de forma persistente | No perder nada de lo que he creado ni mi avance al cerrar y volver a abrir la aplicación | Valentina Gaviria |

---

## Ver también
[Requerimientos](Requerimientos) · [Backlog](Backlog) · [Enunciado del Proyecto](Enunciado-del-Proyecto)
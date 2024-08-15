# Modelo Conceptual de UniRoutine

## Descripción

El modelo conceptual de UniRoutine describe las entidades principales y sus relaciones dentro de la aplicación. UniRoutine es una aplicación móvil para la planificación de rutinas de estudiantes universitarios, que incluye funciones para la gestión de tareas, eventos y recordatorios, así como la visualización del progreso.

## Entidades Principales

### Usuario

- **Atributos:**
  - `ID de Usuario`: Identificador único para cada usuario.
  - `Nombre`: Nombre del usuario.
  - `Correo Electrónico`: Correo electrónico del usuario.
  - `Contraseña`: Contraseña encriptada.
  - `Preferencias de Planificación`: Preferencias de notificaciones y temas.

- **Relaciones:**
  - **Tareas:** Un usuario puede tener múltiples tareas.
  - **Eventos:** Un usuario puede tener múltiples eventos en su calendario.
  - **Recordatorios:** Un usuario puede tener múltiples recordatorios asociados a tareas y eventos.

### Tarea

- **Atributos:**
  - `ID de Tarea`: Identificador único de la tarea.
  - `Título`: Título de la tarea.
  - `Descripción`: Descripción de la tarea.
  - `Fecha de Vencimiento`: Fecha límite para completar la tarea.
  - `Prioridad`: Prioridad de la tarea (Baja, Media, Alta).
  - `Categoría`: Categoría de la tarea (Académica, Personal, etc.).
  - `Estado`: Estado actual de la tarea (Pendiente, En Progreso, Completa).

- **Relaciones:**
  - **Usuario:** Una tarea pertenece a un usuario.
  - **Recordatorios:** Una tarea puede tener uno o más recordatorios.

### Evento

- **Atributos:**
  - `ID de Evento`: Identificador único del evento.
  - `Título`: Título del evento.
  - `Descripción`: Descripción del evento.
  - `Fecha y Hora`: Fecha y hora del evento.
  - `Ubicación`: Ubicación del evento (opcional).

- **Relaciones:**
  - **Usuario:** Un evento pertenece a un usuario.
  - **Recordatorios:** Un evento puede tener uno o más recordatorios.

### Recordatorio

- **Atributos:**
  - `ID de Recordatorio`: Identificador único del recordatorio.
  - `Tipo`: Tipo de recordatorio (Notificación, Correo Electrónico, etc.).
  - `Fecha y Hora de Recordatorio`: Fecha y hora en la que se debe activar el recordatorio.

- **Relaciones:**
  - **Tarea:** Un recordatorio puede estar asociado a una tarea.
  - **Evento:** Un recordatorio puede estar asociado a un evento.

### Progreso

- **Atributos:**
  - `ID de Progreso`: Identificador único del progreso.
  - `Tarea Asociada`: Identificador de la tarea asociada.
  - `Porcentaje de Avance`: Porcentaje de avance de la tarea.
  - `Fecha de Registro`: Fecha en que se registró el avance.

- **Relaciones:**
  - **Tarea:** Un registro de progreso está asociado a una tarea específica.

### Calendario

- **Atributos:**
  - `ID de Calendario`: Identificador único del calendario.
  - `Fecha`: Fecha del evento o tarea en el calendario.
  - `Tipo de Evento`: Tipo de evento (Tarea, Examen, Reunión, etc.).

- **Relaciones:**
  - **Usuario:** Un calendario es específico para cada usuario y muestra sus tareas y eventos.

## Diagrama del Modelo Conceptual

A continuación, se presenta un diagrama que ilustra las relaciones entre las entidades del modelo conceptual:

```plaintext
+----------------+          +--------------+
|    Usuario     |          |    Tarea     |
+----------------+          +--------------+
| ID Usuario     |<-------  | ID Tarea     |
| Nombre         |          | Título       |
| Correo         |          | Descripción  |
| Contraseña     |          | Fecha Venc.  |
| Preferencias   |          | Prioridad    |
+----------------+          | Categoría    |
     |                      | Estado       |
     |                      +--------------+
     |                            |
     |                            | 1
     |                            |
     |                            |
     |                            |
     |                            |
     |                            |
     |                            |
     |                            |
     v                            v
+----------------+          +----------------+
|  Recordatorio  |          |     Evento     |
+----------------+          +----------------+
| ID Recordatorio|          | ID Evento      |
| Tipo           |          | Título         |
| Fecha/Hora     |          | Descripción    |
+----------------+          | Fecha/Hora     |
     |                      | Ubicación      |
     |                      +----------------+
     |                            |
     |                            |
     v                            v
+----------------+          +----------------+
|   Progreso     |          |   Calendario   |
+----------------+          +----------------+
| ID Progreso    |          | ID Calendario  |
| Tarea Asociada |          | Fecha          |
| Porcentaje     |          | Tipo Evento    |
| Fecha Registro |          +----------------+
+----------------+

----

# Modelo Conceptual de UniRoutine

| **Concepto**     | **Descripción**                                   |
|------------------|---------------------------------------------------|
| **Usuario**      | Representa a los usuarios de la app.              |
| **Tarea**        | Representa las tareas a realizar.                 |
| **Evento**       | Representa eventos programados.                   |
| **Recordatorio** | Notificaciones asociadas a tareas y eventos.      |
| **Progreso**     | Avance en la realización de tareas.               |
| **Calendario**   | Calendario integrado con tareas y eventos.        |
| **Tarea-Recordatorio** | Relaciona tareas con recordatorios.         |
| **Evento-Recordatorio** | Relaciona eventos con recordatorios.       |
| **Usuario-Tarea**| Relaciona usuarios con sus tareas.                |
| **Usuario-Evento** | Relaciona usuarios con sus eventos.             |
| **Usuario-Progreso** | Relaciona usuarios con el progreso de tareas. |
| **Usuario-Calen.** | Relaciona usuarios con su calendario.           |

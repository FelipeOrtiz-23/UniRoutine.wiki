# Modelo Conceptual de UniRoutine

--- 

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

---

## Descripción

El modelo conceptual de UniRoutine describe las entidades principales y sus relaciones dentro de la aplicación. UniRoutine es una aplicación móvil para la planificación de rutinas de estudiantes universitarios, que incluye funciones para la gestión de tareas, eventos y recordatorios, así como la visualización del progreso.

--- 

## Entidades Principales

| **Concepto**     | **Descripción**                                   |
|------------------|---------------------------------------------------|
| **Usuario**      | Representa a los usuarios de la app.             |
| **Tarea**        | Representa las tareas a realizar.                |
| **Evento**       | Representa eventos programados.                  |
| **Recordatorio** | Notificaciones asociadas a tareas y eventos.     |
| **Progreso**     | Avance en la realización de tareas.              |
| **Calendario**   | Calendario integrado con tareas y eventos.       |
| **Tarea-Recordatorio** | Relaciona tareas con recordatorios.        |
| **Evento-Recordatorio** | Relaciona eventos con recordatorios.     |
| **Usuario-Tarea**| Relaciona usuarios con sus tareas.               |
| **Usuario-Evento** | Relaciona usuarios con sus eventos.            |
| **Usuario-Progreso** | Relaciona usuarios con el progreso de tareas. |
| **Usuario-Calen.** | Relaciona usuarios con su calendario.           |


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

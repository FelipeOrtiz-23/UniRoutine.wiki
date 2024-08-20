## Diagrama Entidad-Relación

```mermaid
erDiagram
    Usuario {
        int id_usuario
        string nombre
        string correo
        string contraseña
        string preferencias
    }

    Tarea {
        int id_tarea
        string titulo
        string descripcion
        datetime fecha_venc
        string prioridad
        string categoria
        string estado
        int id_usuario
    }

    Recordatorio {
        int id_recordatorio
        string tipo
        datetime fecha_hora
        int id_tarea
    }

    Evento {
        int id_evento
        string titulo
        string descripcion
        datetime fecha_hora
        string ubicacion
        int id_calendario
    }

    Progreso {
        int id_progreso
        int id_tarea
        float porcentaje
        datetime fecha_registro
    }

    Calendario {
        int id_calendario
        datetime fecha
        string tipo_evento
    }

    Notificación {
        int id_notificacion
        int id_usuario
        string tipo
        datetime fecha_hora
        string mensaje
    }

    Usuario ||--o{ Tarea : "tiene"
    Tarea ||--o{ Recordatorio : "tiene"
    Tarea ||--o{ Progreso : "tiene"
    Evento ||--o{ Calendario : "organizado en"
    Usuario ||--o{ Notificación : "recibe"

git add MODEL_CONCEPTUAL.md
git commit -m "Agregar modelo conceptual para FocusFlow"
git push origin main


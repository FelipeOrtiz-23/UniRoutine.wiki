
--- 

## Descripción

El modelo conceptual de FocusFlow es una representación abstracta que define la estructura y las interacciones clave dentro de la aplicación. Este modelo proporciona una visión general de los componentes principales y sus relaciones, facilitando la comprensión de cómo la aplicación organiza y gestiona la información para cumplir con sus objetivos de planificación y productividad.

--- 

![image](https://github.com/user-attachments/assets/7b16e4d1-ffa3-4fd6-8394-b9b62a6ab592)

---



# Modelo Conceptual de FocusFlow

## Entidades Principales

| **Entidad**   | **Atributos Clave**                           | **Descripción**                                                   | **Relaciones**                                     |
|---------------|-----------------------------------------------|-------------------------------------------------------------------|----------------------------------------------------|
| **Usuario**   | `id_usuario`, `nombre`, `correo`, `contraseña`, `preferencias` | Representa a un usuario de la aplicación.                        | - `Tarea`: Relacionado a través de `id_usuario`   |
| **Tarea**     | `id_tarea`, `titulo`, `descripcion`, `fecha_venc`, `prioridad`, `categoria`, `estado`, `id_usuario` | Representa una tarea que el usuario debe completar.               | - `Recordatorio`: Relacionado a través de `id_tarea` <br> - `Progreso`: Relacionado a través de `id_tarea` |
| **Recordatorio** | `id_recordatorio`, `tipo`, `fecha_hora`, `id_tarea` | Notificación para recordar una tarea.                             | - `Tarea`: Relacionado a través de `id_tarea`     |
| **Evento**    | `id_evento`, `titulo`, `descripcion`, `fecha_hora`, `ubicacion`, `id_calendario` | Representa un evento programado en un calendario.                 | - `Calendario`: Relacionado a través de `id_calendario` |
| **Progreso**  | `id_progreso`, `id_tarea`, `porcentaje`, `fecha_registro` | Seguimiento del progreso de una tarea específica.                 | - `Tarea`: Relacionado a través de `id_tarea`     |
| **Calendario**| `id_calendario`, `fecha`, `tipo_evento`      | Representa un calendario que puede contener varios eventos.       | - `Evento`: Relacionado a través de `id_calendario` |
| **Notificación** | `id_notificacion`, `id_usuario`, `tipo`, `fecha_hora`, `mensaje` | Mensajes enviados al usuario para recordatorios y alertas.        | - `Usuario`: Relacionado a través de `id_usuario`  |

---


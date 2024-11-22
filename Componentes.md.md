# Diagrama De Componentes

Esta imagen muestra la arquitectura de una aplicación para gestionar usuarios, eventos, tareas y progreso. Organizada en componentes interconectados, facilita la visualización de perfiles, administración de calendarios, tareas y seguimiento, integrando APIs externas para sincronización y notificaciones.

![image](https://github.com/user-attachments/assets/88eb8b53-3f80-4788-aa38-30201cb95fcf)

## Vista

- **VistaUsuario**:
  - Muestra y gestiona el perfil del usuario.
  - Permite listar la información del usuario y editar el perfil.
- **VistaCalendario**:
  - Permite la visualización y administración de eventos en el calendario.
  - Funcionalidades para listar eventos y detallar eventos específicos.
- **VistaTareas**:
  - Muestra la lista de tareas y su detalle.
  - Funcionalidades para listar y detallar cada tarea.
- **VistaProgreso**:
  - Visualiza el progreso del usuario en tareas y metas.
  - Permite mostrar estadísticas de progreso.

## VistaModelo

- **VistaModelo**:
  - Actúa como intermediario entre la Vista y el Modelo.
  - Transmite datos entre estos componentes y coordina la presentación de información.

![image](https://github.com/user-attachments/assets/8bec3686-1a29-48a3-ab37-9eb8402db45e)


## Repositorio

- **Repositorio**:
  - Centraliza el acceso a los datos.
  - Responsable de coordinar la comunicación entre los distintos DAOs y Adaptadores de Servicio.

## Modelo

- **ServiceAdapterUsuario**:
  - Comunica con la API para operaciones relacionadas con el usuario.
- **UsuarioDAO**:
  - Gestiona el almacenamiento y recuperación de datos de usuario.
- **ServiceAdapterCalendario**:
  - Interfaz para la sincronización y gestión de eventos de calendario.
- **CalendarioDAO**:
  - Responsable de la gestión de eventos en la base de datos.
- **ServiceAdapterTareas**:
  - Facilita la comunicación con la API para datos de tareas.
- **TareasDAO**:
  - Administra el almacenamiento y gestión de tareas.
- **ServiceAdapterProgreso**:
  - Maneja la comunicación con la API para mostrar el progreso del usuario.
- **ProgresoDAO**:
  - Almacena y recupera datos sobre el progreso en tareas y metas.

## API

- **API-Gestor**:
  - Permite la integración con servicios externos como Google Calendar o Outlook.
  - Sincroniza calendarios y gestiona notificaciones relacionadas con tareas y recordatorios.



![image](https://github.com/user-attachments/assets/dc2c7adc-25a7-4f24-92fa-f047a2d95a9e)
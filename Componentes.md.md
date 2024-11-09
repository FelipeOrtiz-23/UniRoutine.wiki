# Diagrama De Componentes

Esta imagen ilustra la arquitectura de una aplicación orientada a la gestión de usuarios, eventos, tareas y seguimiento de progreso. La estructura está organizada en varios componentes que interactúan entre sí para proporcionar una experiencia integrada, permitiendo la visualización de perfiles, la administración de calendarios, la gestión de tareas y el seguimiento del progreso. La arquitectura incluye un componente de interfaz de usuario, intermediarios de datos, un repositorio central, y conectividad con APIs externas para sincronización de datos y notificaciones, lo que facilita una comunicación fluida y un almacenamiento eficiente de la información.


![image](https://github.com/user-attachments/assets/b01591e2-425d-4980-bc82-916b989861a2)


## Componente de Vista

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

## Componente VistaModelo

- **VistaModelo**:
  - Actúa como intermediario entre la Vista y el Modelo.
  - Transmite datos entre estos componentes y coordina la presentación de información.

## Componente Repositorio

- **Repositorio**:
  - Centraliza el acceso a los datos.
  - Responsable de coordinar la comunicación entre los distintos DAOs y Adaptadores de Servicio.

## Componentes de Modelo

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

## Componente API

- **API-Gestor**:
  - Permite la integración con servicios externos como Google Calendar o Outlook.
  - Sincroniza calendarios y gestiona notificaciones relacionadas con tareas y recordatorios.



![image](https://github.com/user-attachments/assets/dc2c7adc-25a7-4f24-92fa-f047a2d95a9e)
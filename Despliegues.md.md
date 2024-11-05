
# Proyecto FocusFlow

## Estructura del Proyecto

Esta imagen ilustra la arquitectura de FocusFlow, una aplicación orientada a la gestión de tareas y la mejora de la productividad. La arquitectura está distribuida entre un cliente móvil y servicios en la nube (AWS). 

![image](https://github.com/user-attachments/assets/6b2d4a5c-cd7a-47eb-8e1c-817e3c76f8ac)


### Equipo Móvil

- **ClienteFocusFlow-movil**: 
  - Actúa como el cliente móvil de la aplicación FocusFlow.
  - Permite a los usuarios gestionar sus tareas, configuraciones y visualizar sus progresos en tiempo real.
  - Se comunica con el servidor en AWS a través de una conexión HTTP en un puerto específico (http - puerto ###).

### AWS

#### Servidor_java

- **Componentes Principales**:
  - **GestionIngreso**: 
    - Responsable de la autenticación de los usuarios y control de acceso.
    - Asegura que solo usuarios autorizados puedan acceder a sus datos personales y configuraciones.
  - **GestionTareas**: 
    - Encargado de gestionar la lógica de negocio relacionada con las tareas.
    - Permite la creación, actualización y seguimiento de las tareas y metas del usuario.
  
  - **Funciones**:
    - Maneja las solicitudes del cliente móvil.
    - Procesa la información y mantiene la integridad de los datos en el sistema.

#### MotorBD-Postgres

- **Base de Datos**:
  - Representa la base de datos en PostgreSQL, ubicada en AWS.
  - Contiene el almacenamiento de datos de FocusFlow.
  - El Servidor_java se conecta a MotorBD-Postgres mediante el protocolo TCP en el puerto 5432.

### Conexiones

- **ClienteFocusFlow-movil ↔ Servidor_java**:
  - Comunicación vía HTTP en un puerto específico.
  - Permite al cliente móvil enviar y recibir datos relacionados con las tareas y el progreso del usuario.

- **Servidor_java ↔ MotorBD-Postgres**:
  - Conexión TCP en el puerto 5432.
  - Asegura la gestión de la base de datos para almacenar y consultar información de manera eficiente.

## Diagrama de Arquitectura

```plaintext
   +----------------------+            +----------------------+
   | ClienteFocusFlow     | <--------> | Servidor_java        |
   | - Gestion de Tareas  | HTTP       | - GestionIngreso      |
   | - Configuraciones    |            | - GestionTareas      |
   +----------------------+            +----------------------+
                                         |
                                         | TCP
                                         |
                                 +----------------------+
                                 | MotorBD-Postgres     |
                                 | - Base de Datos      |
                                 +----------------------+

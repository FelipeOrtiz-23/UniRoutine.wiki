

## Diagrama De Clases

El siguiente diagrama de clases UML representa la arquitectura de la aplicación **FocusFlow**. Describe los componentes principales del sistema, incluyendo los controladores, servicios, repositorios y entidades, así como sus relaciones. Este diseño asegura una estructura clara y modular para la implementación de las funcionalidades clave de la aplicación.

![image](https://github.com/user-attachments/assets/ce463c69-3883-456f-8f8c-5057511469c3)


### 1. Controladores
Los controladores son responsables de manejar las solicitudes de los usuarios:
- **UsuarioController**
  - Métodos:
    - `registrar(usuario: Usuario)`
    - `autenticar(usuario: Usuario)`
    - `actualizarPerfil(usuario: Usuario)`
    - `eliminarCuenta(id: Long)`
- **TareaController**
  - Métodos:
    - `crearTarea(tarea: Tarea)`
    - `editarTarea(id: Long, tarea: Tarea)`
    - `eliminarTarea(id: Long)`
    - `listarTareas(usuarioId: Long)`
    - `buscarTarea(filtro: String)`
- **RecordatorioController**
  - Métodos:
    - `configurarRecordatorio(recordatorio: Recordatorio)`
    - `enviarRecordatorio(usuario: Usuario, tarea: Tarea)`

### 2. Servicios
La capa de servicios contiene la lógica de negocio:
- **UsuarioService**
  - Métodos:
    - `autenticar(usuario: Usuario)`
    - `registrar(usuario: Usuario)`
    - `actualizarPerfil(usuario: Usuario)`
- **TareaService**
  - Métodos:
    - `gestionarTarea(tarea: Tarea)`
    - `obtenerTareasPorUsuario(usuarioId: Long)`
- **RecordatorioService**
  - Métodos:
    - `programarRecordatorio(tarea: Tarea)`
    - `sincronizarCalendario(googleCalendarToken: String)`

### 3. Repositorios
- **UsuarioRepositorio**: Gestiona datos de usuarios.
- **TareaRepositorio**: Gestiona datos de tareas.
- **RecordatorioRepositorio**: Gestiona datos de recordatorios.

### 4. Entidades
- **Usuario**
  - Atributos:
    - `id: Long`
    - `nombre: String`
    - `email: String`
    - `contraseña: String`
    - `fechaRegistro: Date`
- **Tarea**
  - Atributos:
    - `id: Long`
    - `titulo: String`
    - `descripcion: String`
    - `fechaVencimiento: Date`
    - `prioridad: String`
    - `estado: String`
    - `usuarioId: Long`
- **Recordatorio**
  - Atributos:
    - `id: Long`
    - `mensaje: String`
    - `fechaEnvio: Date`
    - `tareaId: Long`

## Relaciones Principales
1. **Controladores -> Servicios**: Los controladores delegan las operaciones a los servicios.
2. **Servicios -> Repositorios**: Los servicios interactúan con la base de datos a través de los repositorios.
3. **Repositorios -> Entidades**: Los repositorios manejan las entidades que representan tablas en la base de datos.


![image](https://github.com/user-attachments/assets/5484fadf-f74a-46a6-855e-d2c09fffaea5)

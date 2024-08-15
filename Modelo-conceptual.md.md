+----------------+          +--------------+
|    Usuario     |          |    Tarea     |
+----------------+          +--------------+
| ID Usuario     |<-------  | ID Tarea     |
| Nombre         |          | Título       |
| Correo         |          | Descripción  |
| Contraseña     |          | Fecha Venc.  |
| Preferencias   |          | Prioridad    |
+----------------+          | Categoría    |
     |                     | Estado       |
     |                     +--------------+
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
     |                     | Ubicación      |
     |                     +----------------+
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

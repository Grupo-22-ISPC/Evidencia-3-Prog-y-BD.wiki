# Base de Datos

Usamos una base de datos MySQL llamada `planificador_usuarios` para guardar la información de forma permanente.

### Tabla `roles`
Guarda los tipos de roles que existen.

| Columna | Descripción                |
|---------|----------------------------|
| id_rol  | Número de ID único del rol. |
| nombre  | Nombre del rol ("Administrador", "Usuario Estándar"). |

### Tabla `usuarios`
Guarda la información de cada persona registrada.

| Columna          | Descripción                                        |
|------------------|----------------------------------------------------|
| id_usuario       | Número de ID único del usuario.                    |
| nombre_usuario   | Nombre que usa para iniciar sesión. ¡No se repite! |
| contraseña       | Su clave para entrar.                              |
| datos_personales | Información extra como su nombre completo o email. |
| id_rol           | Un número que conecta al usuario con su rol en la tabla `roles`. |
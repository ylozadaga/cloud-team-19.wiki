| Identificador | Nombre                   |Endpoints|Descripción Endpoints |Responsable     |
| ------------- | ------------------------ | ------------------------ | ------------------------ | --------------- |
| HU01          | Registrar cuenta         |api/auth/signup          | Permite crear una cuenta de usuario, con los campos usuario, correo electrónico y contraseña. El usuario y el correo electrónico deben ser únicos en la plataforma, la contraseña debe seguir unos lineamientos mínimos de seguridad, además debe ser  solicitada dos veces para que el usuario confirme que ingresa la contraseña  correctamente.| Edwin Torres    |
| HU02          | Iniciar sesión           |/api/auth/login         |  Permite recuperar el token de autorización para consumir los recursos del API suministrando un nombre de usuario y una contraseña correcta de una cuenta  registrada. | Edwin Torres    |
| HU03          | Consultar tareas         |api/tasks               |Permite recuperar todas las tareas de conversión de un usuario autorizado en l aplicación.  | Yosef Lozada    |
| HU04          | Crear tarea              |api/tasks               | Permite crear una nueva tarea de conversión de formatos. El usuario requiere 
autorización.| Alejandro Russi |
| HU05          | Obtener detalle de tarea |api/tasks/<int:id_task> | Permite recuperar la información de una tarea en la aplicación. El usuario requiere 
autorización.| Yosef Lozada    |
| HU06          | Actualizar el formato    |/api/tasks/<int:id_task>| Permite actualizar la información de una tarea en la aplicación, le facilita al usuario actualizar el formato de conversión de un archivo ya disponible en la aplicación. El usuario requiere autorización.| Alejandro Russi |
| HU07          | Eliminar tarea           |api/tasks/<int:id_task>| Permite eliminar una tarea en la aplicación. El usuario requiere autorización.| Nicolas Escobar |
| HU08          | Descargar un archivo     |api/files/<filename>    |  Permite recuperar el archivo original o procesado| Nicolas Escobar |
# Sprint Backlog 1

**Objetivo: Permitir el registro y autenticación de usuarios (cliente o trabajador) para acceder a la app.**

| Código         | HU                                                           | PHU\* | Responsable |
| -------------- | ------------------------------------------------------------ | ----- | ----------- |
| [HU001](HU001) | Registro de cuenta de cliente                                | M     | Samuel      |
| [HU002](HU002) | Registro de cuenta de trabajador                             | M     | Juan David  |
| [HU003](HU003) | Autenticación de usuarios                                    | M     | Samuel      |
| [HU004](HU004) | Gestión de la cuenta                                         | S     | Juan David  |

Tareas

## HU001 - Registro de cuenta cliente

|ID | Tarea | Descripción | PHU*|
|---|-------|-------------|-----------------|
|1.1|Diseñar e implementar formulario de registro|Crear la interfaz con campos: nombre, correo, celular, contraseña y confirmación.|M|
|1.2|Validar datos del cliente|Aplicar validaciones de campos vacíos, formato de correo, duplicados y complejidad de contraseña.|M|
|1.3|Desarrollar servicio backend de registro|Crear endpoint para registrar al cliente, cifrar contraseña y guardar datos en la base de datos.|M|
|1.4|Implementar verificación por correo|Enviar correo con token y activar cuenta solo tras confirmación.|M|
|1.5|Pruebas y mensajes de confirmación|Verificar funcionamiento completo del registro y mostrar mensajes al usuario.|S|

## HU002 - Registro de cuenta trabajador

|ID | Tarea | Descripción | PHU*|
|---|-------|-------------|-----------------|
|2.1|Diseñar e implementar formulario de registro de trabajador|Crear formulario con campos: nombre, correo, celular, contraseña, confirmación y área de servicio.|M|
|2.2|Validar datos del trabajador|Verificar campos vacíos, formato de correo, duplicados, complejidad de contraseña y coincidencia.|M|
|2.3|Desarrollar servicio backend de registro|Crear endpoint para registrar al trabajador, cifrar contraseña y guardar datos en la base de datos.|M|
|2.4|Implementar verificación por correo|Enviar correo de confirmación y activar cuenta solo tras validación.| |
|2.5|Pruebas y mensajes de confirmación|Comprobar funcionamiento completo y mostrar mensajes de éxito o error al usuario.|S|

## HU003 - Autenticación de usuarios

|ID | Tarea | Descripción | PHU*|
|---|-------|-------------|-----------------|
|3.1|Diseñar pantalla de inicio de sesión|Crear formulario con campos de correo y contraseña, y opción para cerrar sesión.|M|
|3.2|Desarrollar servicio backend de autenticación|Implementar endpoint de login con validación de credenciales y generación de token o sesión.|M|
|3.3|Validar credenciales y bloqueos|Mostrar mensaje si las credenciales son incorrectas y bloquear usuario tras 3 intentos fallidos.|M|
|3.4|Implementar cierre de sesión|Configurar función para finalizar sesión y redirigir al usuario a la pantalla de inicio.|M|
|3.5|Pruebas de autenticación|Probar inicio y cierre de sesión con diferentes escenarios (correctos, erróneos, bloqueos).|S|

## HU004 - Gestión de la cuenta cliente

|ID | Tarea | Descripción | PHU*|
|---|-------|-------------|-----------------|
|4.1|Diseñar interfaz de gestión de cuenta del cliente|Crear vista donde el cliente pueda ver, editar o eliminar su información personal.|M|
|4.2|Implementar actualización de datos del cliente|Permitir editar nombre, correo, teléfono y contraseña con validaciones de seguridad.|M|
|4.3|Configurar mensajes y confirmaciones|Mostrar notificaciones claras al cliente al actualizar o eliminar su cuenta.|S|
|4.4|Pruebas de gestión de cuenta|Verificar el correcto funcionamiento de la edición y eliminación de datos.|S|



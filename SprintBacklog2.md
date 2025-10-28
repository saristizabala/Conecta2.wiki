# Sprint Backlog 2

**Objetivo: Permitir que el cliente publique, modifique y elimine servicios, y gestione solicitudes dentro de la app.**

| Código         | HU                                                           | PHU\* | Responsable |
| -------------- | ------------------------------------------------------------ | ----- | ----------- |
| [HU010](HU010) | Gestión de perfil de trabajador                              | M     | Samuel      |
| [HU005](HU005) | Publicación de servicios                                     | M     | Juan David  |
| [HU006](HU006) | Edición y eliminación de servicios publicados                | M     | Juan David  |
| [HU008](HU008) | Solicitud y aceptación de servicios por parte del trabajador | S     | Samuel      |

Tareas

## HU010 - Gestión de perfil de trabajador  

|ID | Tarea | Descripción | PHU*|
|---|-------|-------------|-----------------|
|1.1|Diseñar interfaz de perfil del trabajador|Crear vista donde el trabajador pueda ver y editar sus datos personales, experiencia y certificaciones.|M|
|1.2|Implementar actualización de perfil|Permitir editar datos personales (nombre, correo, teléfono)|M|
|1.3|Pruebas y validación de perfil|Verificar actualización y mensajes de error en distintos escenarios.|S|


## HU005 - Publicación de servicios

|ID | Tarea | Descripción | PHU*|
|---|-------|-------------|-----------------|
|2.1|Diseñar formulario de publicación de servicios|Crear interfaz con campos: título, descripción, categoría, ubicación y fecha estimada.|M|
|2.2|Implementar validaciones del formulario|Validar campos vacíos, fecha válida y categoría existente antes de guardar.|M|
|2.3|Desarrollar servicio backend de publicación|Crear endpoint para registrar el servicio en la base de datos y asociarlo al cliente.M|
|2.4|Mostrar servicio publicado|Mostrar el nuevo servicio en la lista de servicios disponibles y confirmar su creación.|M|
|2.5|Pruebas de publicación|Verificar el flujo completo y los mensajes de error en caso de fallos.|S|

## HU006 - Edición y eliminación de servicios publicados

|ID | Tarea | Descripción | PHU*|
|---|-------|-------------|-----------------|
|3.1|Diseñar vista de gestión de servicios|Crear interfaz donde el cliente pueda ver, editar o eliminar sus servicios publicados.|M|
|3.2|Implementar edición de servicios|Permitir modificar título, descripción, fecha y ubicación solo si el servicio está en estado “pendiente”.|M|
|3.3|Implementar eliminación de servicios|Agregar confirmación antes de eliminar y eliminar el servicio de la lista disponible.|M|
|3.4|Guardar registro de modificación|Registrar fecha y hora de la última edición en la base de datos.|M|
|3.5|Pruebas de edición y eliminación|Verificar funcionamiento completo, mensajes de confirmación y validaciones.|S|

## HU008 - Gestión de la cuenta cliente

|ID | Tarea | Descripción | PHU*|
|---|-------|-------------|-----------------|
|4.1|Lista de servicios “pendientes”|Vista para el trabajador con filtros por categoría/ubicación y detalle (título, descripción, fecha, cliente).|M|
|4.2|Formulario de oferta|Campo de propuesta económica y mensaje opcional con validaciones (no vacío, números válidos).|M|
|4.3|API de postulación|Endpoint para crear la postulación: verifica estado pendiente, una postulación por trabajador/servicio, guarda fecha/hora.|M|
|4.4|Vista de ofertas para el cliente|Listado de ofertas recibidas por servicio (monto, mensaje, fecha, trabajador) para su evaluación/selección.|M|


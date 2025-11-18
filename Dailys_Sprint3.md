## Sprint 3

---

### N°1  
**Fecha:** 28/10/2025  
**Hora:** 09:20 a.m.  
**Asistentes:** Developers: Samuel / Juan David  

| HU     | Developer     | ¿Qué ha hecho?  | Bloqueantes                                                   | ¿Qué voy a hacer? |
|--------|---------------|-----------------|---------------------------------------------------------------|-------------------|
| HU-014 | Samuel        | - Inicié la mejora del formulario "Solicitud de Servicio" (HU014).               | no se tienen categorias para asignar correctamente los servicios a los trabajadores correctos, es decir a los que ofrecen el mismo servicio                                                          | - añadir un campo (menú desplegable) de "Categorías" de servicio en el formulario de solicitud de servicios.      |
| HU-016 | Juan David    | - Inicié el análisis de HU016 (Gestión de ofertas).                 |  Si la solicitud no tiene categoría, no puedo filtrarla para los trabajadores. | Modificar la interfaz de Registro de Trabajador (Deuda Técnica de HU010) para añadir un menú desplegable donde elija su categoría. |

---

### N°2  
**Fecha:** 30/10/2025  
**Hora:** 09:20 a.m.  
**Asistentes:** Developers: Samuel / Juan David  

| HU     | Developer     | ¿Qué ha hecho?  | Bloqueantes                                                   | ¿Qué voy a hacer? |
|--------|---------------|-----------------|---------------------------------------------------------------|-------------------|
| HU-0014 | Samuel        | Terminé la modificación de la interfaz (frontend) de HU014. El formulario para solicitar servicios ya tiene el campo con el menú desplegable de categorías.              |    - La lógica del backend aún no filtra por categorias del trabajador                                                           | - Implementar la lógica para que las solicitudes se envíen solo a trabajadores de la misma categoría.            |
| HU-0016 | Juan David    | - Terminé la modificación en la interfaz de Registro de Trabajador. El trabajador ya puede escoger su categoría (ej: "Aseo").               |     - No hay bloqueantes.                                                          |  - Empezar la lógica de HU016 (Enviar ofertas), permitiendo que el trabajador envíe precio, y descripcion|

---

### N°3  
**Fecha:** 04/11/2025  
**Hora:** 09:20 a.m.  
**Asistentes:** Developers: Samuel / Juan David  

| HU     | Developer     | ¿Qué ha hecho?  | Bloqueantes                                                   | ¿Qué voy a hacer? |
|--------|---------------|-----------------|---------------------------------------------------------------|-------------------|
| HU-0014 | Samuel        |  - Se completó la lógica de matching (HU014). Las solicitudes de servicios (ej: "Aseo") ya son enviadas correctamente solo a los trabajadores con la misma categoría ("Aseo").              |  - No hay bloqueantes.                                                             |  - Implementar la vista del cliente (HU015) para que pueda ver las ofertas que recibe en su solicitud.                 |
| HU-016 | Juan David    | - Se implementó la lógica base para "Enviar oferta" (HU016) y los trabajadores ya ven solo las solicitudes de su categoría.                |   aun no se pueden realizar contraofertas, es decir,  no se puede hacer una negociación                                                            | Implementar la lógica de "contraoferta" (modificar oferta), permitiendo la negociación que describe la HU.                  |


---

### N°4  
**Fecha:** 06/11/2025  
**Hora:** 09:20 a.m.  
**Asistentes:** Developers: Samuel / Juan David  

| HU     | Developer     | ¿Qué ha hecho?  | Bloqueantes                                                   | ¿Qué voy a hacer? |
|--------|---------------|-----------------|---------------------------------------------------------------|-------------------|
| HU-015 | Samuel        | - Implementada la vista del cliente para ver ofertas (HU015). Realicé pruebas con Juan David, el flujo de negociación (oferta/contraoferta) funciona. | No hay bloqueantes                                                              |  voy a realizar unas mejoras generales en la app: 1. pedir la contraseña anterior para poder modificar la contraseña 2. quitar el campo de modificar correo en la gestion de cuentas, ya que el correo no debe ser modificado 3. modificar en el backend que los servicios tengan fechas de vencimiento, es decir que se eliminen cuando la fecha solicitada ya no esta vigente |
| HU-016 | Juan David    | - Terminé la lógica de negociación (HU016). El trabajador puede enviar ofertas y modificarlas (contraoferta). El flujo de chat/negociación funciona.               |   Al aceptar la oferta el estado no cambia de pendiente a en curso y aun sigue dejando hacer contraofertas o incluso deja modificar el servicio                                                           | - Depurar el controlador de Aceptación (HU015) para identificar por qué el estado no se actualiza en la BD.                  |



---

### N°5  
**Fecha:** 11/11/2025  
**Hora:** 09:20 a.m.  
**Asistentes:** Developers: Samuel / Juan David  

| HU     | Developer     | ¿Qué ha hecho?  | Bloqueantes                                                   | ¿Qué voy a hacer? |
|--------|---------------|-----------------|---------------------------------------------------------------|-------------------|
| Deuda Técnica | Samuel        | he realizado las modificaciones pendientes en los formularios y en la actualización de los datos |  aun no valida si la contraseña ingresada es igual a la actual, para poder realizar la modificacion de la nueva contraseña                                                    |  voy a mejorar el servicio en el backend para que valide que las contraseñas|
| HU-015 | Juan David    | - Revisé el controlador de HU015. La lógica de negociación (HU016) está bien, pero la aceptación (HU015) falla al actualizar la BD.                |    El problema persiste. El servicio no pasa de "Pendiente" a "En Curso" cuando se acepta el acuerdo. | Revisar la lógica de la transacción en el endpoint de "Aceptar Oferta" y hacer que funcione el servicio|

---

### N°6  
**Fecha:** 13/11/2025  
**Hora:** 09:20 a.m.  
**Asistentes:** Developers: Samuel / Juan David  

| HU     | Developer     | ¿Qué ha hecho?  | Bloqueantes                                                   | ¿Qué voy a hacer? |
|--------|---------------|-----------------|---------------------------------------------------------------|-------------------|
| Deuda Técnica | Samuel        | ya valida si la contraseña ingresada es igual a la actual, para poder realizar la modificación de la nueva contraseña     |  no hay bloqueantes  | colaborar en el desarrollo de la pasarela de pagos junto a mi compañero|
| HU-015 | Juan David    | - se mejoro la lógica de la transacción en el endpoint de "Aceptar Oferta" y funciona el servicio, cambia el estado a pendiente de pago   | no hay bloqueantes |desarrollar la pasarela de pago para que se puedan simular pagos dentro de la app  |

---

### N°7  
**Fecha:** 18/11/2025  
**Hora:** 09:20 a.m.  
**Asistentes:** Developers: Samuel / Juan David  

| HU     | Developer     | ¿Qué ha hecho?  | Bloqueantes                                                   | ¿Qué voy a hacer? |
|--------|---------------|-----------------|---------------------------------------------------------------|-------------------|
| Deuda Técnica | Samuel        | ya valida si la contraseña ingresada es igual a la actual, para poder realizar la modificacion de la nueva contraseña     |  no hay bloqueantes  | colaborar en el desarrollo de la pasarela de pagos junto a mi compañero|
| HU-015 | Juan David    | - se mejoro la lógica de la transacción en el endpoint de "Aceptar Oferta" y funciona el servicio, cambia el estado a pendiente de pago   | no hay bloqueantes |desarrollar la pasarela de pago para que se puedan simular pagos dentro de la app  |




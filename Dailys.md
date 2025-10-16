# Registro de Sprints

## Sprint 1

---

### N°1  
**Fecha:** 18/09/2025  
**Hora:** 9:50 a.m.  
**Asistentes:** Developers: Samuel / Juan David  

| HU     | Developer | ¿Qué ha hecho?                                                                 | Bloqueantes                                                   | ¿Qué voy a hacer? |
|--------|-----------|---------------------------------------------------------------------------------|---------------------------------------------------------------|-------------------|
| HU-001 | Samuel    | - Crear servicio para registrar la cuenta del cliente                           | No autentica el usuario, solo se crearon los atributos         | probar y crear el funcionamiento del registro del cliente            |
| HU-002 | Juan David| - Crear servicio para registrar la cuenta del trabajador                        | Problema para probar el backend en servicio POST              | Enviar datos para probar envio de los datos por POST           |

---

###  N°2  
**Fecha:** 22/09/2025  
**Hora:** 7:00 p.m.  
**Asistentes:** Developers: Samuel / Juan David  

| HU     | Developer | ¿Qué ha hecho?                                                                 | Bloqueantes                                                   | ¿Qué voy a hacer? |
|--------|-----------|---------------------------------------------------------------------------------|---------------------------------------------------------------|-------------------|
| HU-001 | Samuel    | - Perfeccionar el servicio para autenticar la cuenta del cliente                | Problemas al cargarlo, no funciona la función JavaMail         | correcto funcionamiento del registro del usuario            |
| HU-002 | Juan David| - Pruebas de registro con servicio POST y GET frontend en Flutter     | Visualización y conexión del backend con Flutter              | Solucionar conexiones de las apis para visualizar el formulario de resgistro-trabajador en flutter        |

---

###  N°3  
**Fecha:** 23/09/2025  
**Hora:** 8:00 p.m.  
**Asistentes:** Developers: Samuel / Juan David  

| HU     | Developer | ¿Qué ha hecho?                                                                 | Bloqueantes                                                   | ¿Qué voy a hacer? |
|--------|-----------|---------------------------------------------------------------------------------|---------------------------------------------------------------|-------------------|
| HU-003 | Samuel    | - Usuario registrado, revisa que correo y teléfono no se repitan y envía token al correo para verificar el usuario | Aún no se realiza el frontend, el servicio solo funciona como backend | realizar el frontend para visualizar parte de la aplicación |
| HU-002 | Juan David| - Servicio realizado, conexión con el frontend y correcto funcionamiento        | No aplica                                                     | Se procede a realizar la H004 |            |

---

###  N°4  
**Fecha:** 25/09/2025  
**Hora:** 2:00 p.m.  
**Asistentes:** Developers: Samuel / Juan David  

| HU     | Developer | ¿Qué ha hecho?                                                                 | Bloqueantes                                                   | ¿Qué voy a hacer? |
|--------|-----------|---------------------------------------------------------------------------------|---------------------------------------------------------------|-------------------|
| HU-003 | Samuel    | - Se realizó el frontend correspondiente al formulario de registro e inicio de sesión | No se ha logrado conectar el backend con el frontend          |   se realizará la conexion del frontend con los ervicios de registro e inicio de sesion         |
| HU-004 | Juan David| - Servicio realizado en el backend, el usuario puede gestionar los datos         | No se ha conectado con el frontend                            | Realizar la visualización en flutter para probar la edición de datos personales|        |


## Sprint 2

---

### N°1  
**Fecha:** 30/09/2025  
**Hora:** 09:10 a.m.  
**Asistentes:** Developers: Samuel / Juan David  

| HU     | Developer | ¿Qué ha hecho?                                                                 | Bloqueantes                                                   | ¿Qué voy a hacer? |
|--------|-----------|---------------------------------------------------------------------------------|---------------------------------------------------------------|-------------------|
| HU-003 | Samuel| - Se logra la conexión del frontend con el backend y se registra y el usuario puede iniciar sesión                   | no hay bloqueantes      | Reponer la deuda técnica en la BD porque no se ha cargado a render           |
| HU-004 | Juan David    | - Se realiza la interfaz para el usuario y puede guardar los datos editados  | no hay bloqueantes    | seguir con HU005          |

---

### N°2  
**Fecha:** 14/10/2025  
**Hora:** 09:10 a.m.  
**Asistentes:** Developers: Samuel / Juan David  

| HU     | Developer | ¿Qué ha hecho?                                                                 | Bloqueantes                                                   | ¿Qué voy a hacer? |
|--------|-----------|---------------------------------------------------------------------------------|---------------------------------------------------------------|-------------------|
| HU-005 | Juan David    | - Creación de controladores, tabla en la base de datos de los servicios. Por el lado de frontend, visualización de publicación de nuevos servicios                          | Falta modificar la lógica del login para guardar el JWT para publicar un servicio que corresponda a ese único usuario del login      | Solucionar problema con la api de creación del servicio para poder crearlo y que el perfil de cliente pueda visualizarlo en su interfaz          |
| Deuda Tecnica | Samuel| - Se modifico la app para que utilizara como BD postgres en lugar de h2 y se conecto la BD a render   | se desconecto el frontend del backend           | reconexion del Backend y el frontend            |

---


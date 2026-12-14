* Transporte

  * Se utiliza el protocolo TCP porque garantiza la entrega de datos y eso es una prioridad a tener a cambio de tener una menor velocidad de transporte.
  * La comunicación se realiza en dos direcciones: solicitudes (cliente -> servidor) y respuestas (servidor -> cliente).
  * Al paquete se le agrega un campo "header" que contiene el tamaño del paquete, lo que permite que al leer bytes del buffer de recepción, solo se lean los bytes que pertenecen al paquete y no se lean demás.



* Estructura del paquete



Header

|**Campo**|**Tipo**|**Descripción**|
|-|-|-|
|Tipo|char|Identifica el mensaje (ver sección 3)|
|Longitud|size\_t|Cantidad de bytes del payload (varía según el tipo de mensaje)|



Payload

|**Campo**|**Tipo**|**Descripción**|
|-|-|-|
|Payload|struct|Estructura de datos según el tipo de mensaje|



Tamaño de un paquete: header + payload (según el tipo)

Tamaño máximo de un paquete: header + payload (del tipo más grande)



* Tipos de mensaje



Solicitudes

|**Tipo**|**Nombre**|**Caso de uso**|
|-|-|-|
|a|Autenticación|Iniciar sesión|
|b|Registro|Registrar cuenta|
|c|Selección de chat|Leer conversación|
|d|Envío de mensaje|Enviar mensaje|



Respuestas

|**Tipo**|**Nombre**|**Caso de uso**|
|-|-|-|
|A|Autenticación|Iniciar sesión|
|B|Registro|Registrar cuenta|
|C|Selección de chat|Leer conversación|
|D|Envío de mensaje|Enviar mensaje|
|E|Recepción de mensaje|Leer conversación|



* Payloads



Solicitudes

|**Tipo**|**Campos**|
|-|-|
|Autenticación|Nombre de usuario, contraseña|
|Registro|Nombre de usuario, contraseña, correo electrónico|
|Selección de chat|Nombre de usuario del chat seleccionado|
|Envío de mensaje|Id del usuario receptor, texto del mensaje|



Respuestas

|**Tipo**|**Campos**|
|-|-|
|Autenticación|Estado de respuesta, id del usuario|
|Registro|Estado de respuesta, id del usuario|
|Selección de chat|Estado de respuesta, id del usuario del chat seleccionado|
|Envío de mensaje|Estado de respuesta|
|Recepción de mensaje|Id del usuario emisor del mensaje, texto del mensaje|





* Códigos de estado



|**Código**|**Nombre**|**Significado**|**Tipos de respuestas que pueden devolver este estado**|
|-|-|-|-|
|a|RESPUESTA\_EXITO|Operación exitosa|A/B/C/D|
|b|RESPUESTA\_ERROR\_SERVIDOR|Falla interna del servidor|A/B/C/D|
|c|RESPUESTA\_ERROR\_OPERACION\_INVALIDA|La realización de la solicitud no es permitida|A/C/D|
|d|RESPUESTA\_ERROR\_CREDENCIALES\_INVALIDAS|El nombre de usuario y/o contraseña incorrectos|A/B|
|e|RESPUESTA\_ERROR\_NOMBRE\_YA\_EXISTENTE|El nombre de usuario ya se encuentra en uso|B|
|f|RESPUESTA\_ERROR\_CORREO\_YA\_EXISTENTE|El correo electrónico ya se encuentra en uso|B|





* Estado de sesión

  * Las solicitudes que se aceptan sin que el cliente se encuentre autenticado son: a/b



* Decisiones de diseño

  * El protocolo de red asume la misma arquitectura y compilador en el cliente y en el servidor para evitar problemas de padding.



* Comportamiento ante errores



|**Situación**|**Reacción**|
|-|-|
|Recepción de un tipo de mensaje inválido|Se descarta el paquete y se cierra la conexión (en ambos sentidos)|
|Recepción de un header incompleto|Se descarta el paquete y se cierra la conexión (en ambos sentidos)|
|Recepción de un payload incompleto|Se descarta el paquete y se cierra la conexión (en ambos sentidos)|
|Recepción de un paquete demasiado grande|Se tiene en cuenta solo los datos que pertenecen a la longitud el paquete|
|Enviar una respuesta a un cliente cuyo buffer de recepción se encuentra lleno|Se desconecta al cliente|




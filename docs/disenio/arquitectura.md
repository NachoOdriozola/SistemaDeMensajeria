##### Arquitectura de software: cliente-servidor



* Requisitos que condicionan la arquitectura



|**Requisito**|**Qué exige a la arquitectura**|
|-|-|
|Entrega de mensajes aunque el receptor esté desconectado|Un componente siempre disponible que almacene mensajes hasta que el destinatario se conecte|
|Gestión de usuarios|Un único punto que decida la unicidad y autentique|
|Estado de conexión del usuario y de sus contactos|Un componente que conozca quién está conectado y pueda avisar a los demas|
|Notificaciones de eventos|Capacidad de iniciar comunicación hacia un cliente sin que este la solicite|



Todos los requisitos comparten la característica que dependen de información o decisiones que no pertenecen a un único usuario. Esto lleva a la necesidad de una autoridad central.



* Arquitectura elegida

  * Decisión:
El sistema adopta una arquitectura cliente-servidor con un programa servidor central y múltiples programas clientes que se conectan y comunican con el mediante TCP con un protocolo propio.
  * Cómo se aplica:

    * Servidor: es el único que posee las reglas y los datos

      * Autentica usuarios y valida las reglas de negocio.
      * Persiste los datos (usuarios, mensajes, contactos, restricciones, etc).
      * Conoce que clientes se encuentran conectados.
      * Se comunica con clientes y sistemas externos.
    * Cliente: se limita a la interacción con el usuario

      * Muestra la interfaz.
      * Recibe las acciones del usuario y muestra las respuestas.
    * Atención de clientes en el servidor

      * El servidor atiende a todos los clientes desde un único bucle, sin hilos por conexión.
      * Los clientes no autenticados se almacenan en una lista doblemente enlazada, y los autenticados en una tabla hash. La separación mantiene una organización de los clientes y permite localizar rápidamente a un cliente autenticado, por ejemplo, para enviarle un mensaje.
      * En cada vuelta del bucle principal, el servidor recorre ambas estructuras preguntando a cada cliente si envió datos (una solicitud). De cada cliente toma una única solicitud que envió y la almacena en una cola de solicitudes. El límite de una solicitud por cliente evita que un cliente monopolice el servidor, proviniendo la starvation de los demás.
      * Las solicitudes se procesan en orden de llegada.
      * Como cualquier cliente puede enviar bytes al servidor sin pasar por la aplicación del cliente, las reglas de negocio y la autenticación se validan siempre en el servidor, y la interfaz de la aplicación solo las replica para mejorar la experiencia de usuario.
  * Por qué es el estilo adecuado: cada requisito necesita un punto central. En cliente-servidor, ese punto central es el servidor y los clientes obtienen información y realizan operaciones mediante él.
* Limitaciones

  * Único punto de falla: si el servidor cae, ningún cliente puede operar. Los datos persistidos sobreviven a la caída, pero el servicio no.
  * Procesamiento secuencial: al procesar una solicitud por vez, una operación lenta (por ejemplo, un acceso a la base de datos) demora a todos los clientes.
  * Escalabilidad: preguntar a cada cliente si envió datos requiere recorrer todas las conexiones en cada iteración del bucle principal, lo que el costo crece linealmente con la cantidad de clientes conectados.




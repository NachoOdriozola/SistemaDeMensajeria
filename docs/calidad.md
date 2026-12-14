* Usabilidad:

  * Interfaz de usuario (usuario): interfaz de usuario sencilla, útil y agradable a la vista que facilite al usuario el uso de la aplicación. Debe incluir todas las características pero no debe estar sobrecargada de opciones. Además, debe ser una interfaz similar a las que los usuarios se encuentran acostumbrados.
  * Gestión de usuarios (usuario): interfaz clara para que el usuario se sienta seguro con sus datos y que pueda tomar las medidas que necesite fácilmente sobre ellos.
  * Visualización de mensajes (usuario): el usuario debe poder ver la escritura de su mensaje de texto antes de su envío y visualizar claramente los mensajes enviados y recibidos con otros usuarios.
  * Transparencia del estado del sistema (usuario): darle feedback sobre qué está procesando la aplicación y los resultados de sus acciones para evitar incertidumbre.
  * Administración del servidor (servidor): el servidor debe proporcionar una salida clara en un archivo y en la consola que permita al administrador comprender fácilmente el estado del sistema, las conexiones activas, servicios prestados y errores ocurridos.



* Confiabilidad:

  * Gestión de persistencia (servidor): preservar de forma consistente los datos de los usuarios.
  * Envío y reenvío de mensajes (servidor): comprometer que los mensajes enviados por los usuarios se preserven y entreguen correctamente a los destinatarios.
  * Recuperación (servidor): el sistema debe poder recuperarse correctamente tras reinicios del servidor sin afectar la integridad de los datos persistidos.
  * Gestión de clientes (servidor): gestionar las conexiones y comunicaciones de los clientes de forma robusta, detectando desconexiones y evitando pérdidas de solicitudes o respuestas.



* Eficiencia:

  * Optimización (sistema): el sistema debe utilizar los recursos de forma eficiente, evitando consumos innecesarios de memoria, procesamiento y almacenamiento.
  * Procesamiento de solicitudes (servidor): recibir, procesar y responder las solicitudes de los usuarios en tiempos adecuados, accediendo a la base de datos con consultas óptimas.
  * Cantidad de usuarios (servidor): el sistema debe escalar razonablemente ante un aumento moderado de usuarios concurrentes sin degradar significativamente su rendimiento.
  * Experiencia (usuario) : minimizar tiempos de carga y espera, garantizar una navegación fluida sobre la interfaz y un envío y recepción de mensajes con baja latencia percibida.



* Mantenibilidad:

  * Actualizaciones y anomalías (sistema): el sistema debe contar con un diseño claro y organizado, con código modular y documentado, que facilite la incorporación de nuevas funcionalidades y que pueda detectar fallos y solucionar errores rápidamente.
  * Gestión de persistencia (servidor): diseño de base de datos claro que permita su modificación, mantenimiento y depuración simple sin afectar los datos existentes.



* Seguridad:

  * Gestión de usuarios (sistema): proteger el acceso a las cuentas de los usuarios mediante credenciales válidas.
  * Gestión de registros (sistema): no mostrar información sensible en registros de error, avisos e información.
  * Gestión de persistencia (servidor): almacenar los datos sensibles de los usuarios (como las contraseñas) hasheadas.



* Portabilidad:

  * Ejecución (cliente): la aplicación del usuario debe estar diseñada para ejecutarse en el sistema operativo Windows.
  * Ejecución (servidor): el servidor debe estar modularizado para permitir su ejecución con el sistema operativo Windows y Linux.



* Accesibilidad:

  * Interfaz del usuario (usuario): establecer textos legibles y contraste adecuado para mejor legibilidad, ni requerir acciones complejas sobre las funcionalidades.


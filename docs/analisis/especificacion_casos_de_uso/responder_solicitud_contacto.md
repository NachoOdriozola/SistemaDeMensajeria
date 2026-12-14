* **Nombre:** Responder solicitud de contacto
* **Tipo de caso de uso:** Base
* **Descripción general:** El usuario responde las solicitudes de contacto recibidas por parte de otros usuarios. Dependiendo la respuesta, se genera una relación de contacto o no. El emisor puede no estar conectado en tiempo real.
* **Actor principal:** Usuario
* **Actor secundario:** -
* **Autor:** Odriozola, Ignacio
* **Fecha de creación:** 17/11/2026
* **Puntos de extensión:** -
* **Precondiciones:** El usuario debe estar autenticado.
* **Flujo normal:**

  1. El usuario inicia el caso de uso Responder solicitud de contacto.
  2. El sistema incluye el caso de uso Mostrar solicitud de contacto.
  3. Por cada solicitud de contacto recibida:

     1. El usuario oprime "Aceptar".
     2. El sistema almacena la relación de contacto.
     3. El sistema muestra al usuario como contacto.
     4. El sistema notifica y muestra el nuevo contacto al usuario al emisor de la solicitud.
     5. El sistema elimina la solicitud de contacto.
     6. El sistema deja de mostrar la solicitud de contacto.
  4. Fin de caso de uso.
* **Flujos alternativos:**

  * A0: Cancelación.

    * \*) En cualquier momento antes del paso 3.1.
    * \*.1.1) El usuario oprime "Cancelar".
    * \*.1.2) Fin de caso de uso.
  * A1: El usuario no tiene solicitudes de contacto para procesar.

    * 3.1.1.1) El sistema muestra "No recibiste solicitudes de contacto".
    * 3.1.1.2) Fin de caso de uso.
  * A2: El usuario rechaza una solicitud de contacto.

    * 3.1.2.1) El usuario oprime "Rechazar".
    * 3.1.2.2) Continúa en el paso 3.5.
  * A3: El usuario emisor de la solicitud de contacto no está conectado.

    * 3.4.1.1) El sistema no envía ni muestra el nuevo contacto.
    * 3.4.1.2) Continúa en el paso 3.5.
* **Postcondición:** El usuario respondió las solicitudes de contacto, generó relaciones de contacto y las visualizó, y el sistema almacenó las relaciones de contacto, eliminó las solicitudes y notificó y mostró los nuevos contactos a los emisores de las solicitudes.


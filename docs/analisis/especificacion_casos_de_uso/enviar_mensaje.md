* **Nombre:** Enviar mensaje
* **Tipo de caso de uso:** Base
* **Descripción general:** El usuario le envía un mensaje de texto a un contacto. El destinatario puede no estar conectado.
* **Actor principal:** Usuario
* **Actor secundario:** -
* **Autor:** Odriozola, Ignacio
* **Fecha de creación:** 17/11/2026
* **Puntos de extensión:** -
* **Precondiciones:** El usuario emisor debe estar autenticado. Los usuarios emisor y receptor deben tener una relación de contacto. El usuario tiene los contactos cargados.
* **Flujo normal:**

  1. El usuario inicia el caso de uso Enviar mensaje.
  2. El usuario selecciona el contacto al que le quiere enviar un mensaje.
  3. El sistema muestra la vista de conversación con el contacto seleccionado.
  4. El usuario carga un mensaje de texto.
  5. El usuario oprime "Enviar".
  6. El sistema almacena y muestra el mensaje.
  7. El sistema notifica y muestra el mensaje al usuario receptor.
  8. Fin de caso de uso.
* **Flujos alternativos:**

  * A0: Cancelación.

    * \*) En cualquier momento antes del paso 5.
    * \*.1.1) El usuario cambia de contacto o de interfaz.
    * \*.1.2) Fin de caso de uso.
  * A1: El mensaje de texto está vacío.

    * 6.1.1) El sistema muestra "El mensaje está vacío.".
    * 6.1.2) Continúa en el paso 4.
  * A2: El mensaje de texto está compuesto únicamente por espacios.

    * 6.2.1) El sistema muestra "El mensaje de texto contiene únicamente espacios".
    * 6.2.2) Continúa en el paso 4.
  * A3: El contacto no se encuentra conectado.

    * 7.1.1) El sistema no notifica ni muestra el mensaje.
    * 7.1.2) Continúa en el paso 8.
* **Postcondición:** El usuario le envió un mensaje a un contacto y el sistema lo almacenó, mostró y notificó al receptor.


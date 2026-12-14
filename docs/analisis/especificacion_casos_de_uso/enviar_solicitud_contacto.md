* **Nombre:** Enviar solicitud de contacto
* **Tipo de caso de uso:** Base
* **Descripción general:** El usuario le envía una solicitud de contactos a otro usuario. El envío no genera la relación de contacto. El destinatario puede no estar conectado en tiempo real.
* **Actor principal:** Usuario
* **Actor secundario:** -
* **Autor:** Odriozola, Ignacio
* **Fecha de creación:** 17/11/2026
* **Puntos de extensión:** -
* **Precondiciones:** El usuario debe estar autenticado. El usuario tiene los contactos cargados.
* **Flujo normal:**

  1. El usuario inicia el caso de uso Enviar solicitud de contacto.
  2. El usuario carga el nombre de usuario al que le desea enviar una solicitud de contacto.
  3. El usuario oprime "Enviar".
  4. El sistema almacena la solicitud de contacto.
  5. El sistema muestra y notifica la solicitud de contacto al usuario destinatario.
  6. El sistema muestra "Se envió la solicitud de contacto.".
  7. Fin de caso de uso.
* **Flujos alternativos:**

  * A0: Cancelación.

    * \*) En cualquier momento antes del paso 3.
    * \*.1.1) El usuario cambia de interfaz.
    * \*.1.2) Fin de caso de uso.
  * A1: El usuario al que le desea enviar una solicitud de contacto no existe.

    * 4.1.1) El sistema muestra "Usuario no encontrado.".
    * 4.1.2) Continúa en el paso 2.
  * A2: El usuario al que le desea enviar una solicitud de contacto ya es un contacto.

    * 4.2.1) El sistema muestra "El usuario ya es un contacto.".
    * 4.2.2) Continúa en el paso 2.
  * A3: El usuario al que le desea enviar una solicitud de contacto es el propio usuario.

    * 4.3.1) El sistema muestra "No se puede enviar una solicitud de contacto a su propio usuario".
    * 4.3.2) Continúa en el paso 2.
  * A4: Ya se le envió una solicitud de contacto a ese usuario.

    * 4.4.1) El sistema muestra "Ya se envió una solicitud de contacto a ese usuario.".
    * 4.4.2) Continúa en el paso 2.
  * A5: Ya se recibió una solicitud de contacto de ese usuario.

    * 4.5.1) El sistema muestra "Ya se recibió una solicitud de contacto de ese usuario.".
    * 4.5.2) Continúa en el paso 2.
  * A6: El usuario destinatario no se encuentra conectado.

    * 5.1.1) El sistema no muestra ni notifica la solicitud de contacto.
    * 5.1.2) Continúa en el paso 6.
* **Postcondición:** El usuario envió la solicitud de contacto y el sistema la almacenó y se la mostró y notificó al usuario destinatario.


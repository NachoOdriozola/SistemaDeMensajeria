* **Nombre:** Leer conversación
* **Tipo de caso de uso:** Base
* **Descripción general:** El usuario lee todos los mensajes de texto intercambiados con un contacto. El destinatario puede no estar conectado.
* **Actor principal:** Usuario
* **Actor secundario:** Contacto del usuario
* **Autor:** Odriozola, Ignacio
* **Fecha de creación:** 17/11/2026
* **Puntos de extensión:** -
* **Precondiciones:** El usuario debe estar autenticado y tener una relación de contacto con el usuario del que quiere leer la conversación. Los contactos deben estar cargados.
* **Flujo normal:**

  1. El usuario inicia el caso de uso Leer conversación.
  2. El usuario selecciona el contacto con el que quiere leer la conversación.
  3. El sistema muestra la vista de conversación con el contacto.
  4. El sistema carga y muestra todos los mensajes de texto intercambiados en orden cronológico, con los más recientes al final.
  5. El usuario lee los mensajes.
  6. Fin de caso de uso.
* **Flujos alternativos:**

  * A0: Cancelación.

    * \*) En cualquier momento antes del paso 6.
    * \*.1.1) El usuario cambia de contacto o de interfaz.
    * \*.1.2) Fin de caso de uso.
  * A1: La conversación no tiene ningún mensaje.

    * 4.1.1) El sistema muestra "No se intercambiaron mensajes.".
    * 4.1.2) Continúa en el paso 2.
  * A2: Llega un mensaje nuevo mientras el usuario tiene abierto el chat con el contacto.

    * 4.2.1) El sistema carga y muestra el nuevo mensaje recibido.
    * 4.2.2) Continúa en el paso 5.
* **Postcondición:** El sistema mostró todos los mensajes de texto intercambiados, incluso los recien recibidos, y el usuario los leyó.


* **Nombre:** Recuperar nombre de usuario
* **Tipo de caso de uso:** Extendido
* **Descripción general:** El usuario que no recuerda el nombre de usuario de su cuenta para iniciar sesión, se le envía el nombre al correo electrónico asociado de la cuenta.
* **Actor principal:** Usuario
* **Actor secundario:** Sistema de correo electrónico.
* **Autor:** Odriozola, Ignacio
* **Fecha de creación:** 17/11/2026
* **Puntos de extensión:** -
* **Precondiciones:** El usuario debe tener una cuenta.
* **Flujo normal:**

  1. El usuario inicia el caso de uso Recuperar nombre de usuario.
  2. El usuario carga el correo electrónico de la cuenta.
  3. El usuario oprime "Enviar".
  4. El sistema envía al correo electrónico el nombre del usuario mediante el sistema de correo electrónico.
  5. El sistema muestra "Si el correo electrónico está registrado, se envió el nombre de usuario.".
  6. Fin de caso de uso.
* **Flujos alternativos:**

  * A0: Cancelación.

    * \*) En cualquier momento antes del paso 3.
    * \*.1.1) El usuario cambia de interfaz.
    * \*.1.2) Fin de caso de uso.
  * A1: No existe una cuenta con el correo electrónico ingresado.

    * 4.1.1) El sistema no envía nada al correo electrónico.
    * 4.1.2) Continúa en el paso 5.
* **Postcondición:** El usuario recuperó su nombre de usuario.


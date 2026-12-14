* **Nombre:** Actualizar cuenta
* **Tipo de caso de uso:** Base
* **Descripción general:** El usuario actualiza los datos de su cuenta. El usuario puede actualizar los datos que el quiera, no es necesario que sean siempre todos.
* **Actor principal:** Usuario
* **Actor secundario:** -
* **Autor:** Odriozola, Ignacio
* **Fecha de creación:** 17/11/2026
* **Puntos de extensión:** -
* **Precondiciones:** El usuario debe estar autenticado. Las restricciones para el nombre de usuario y contraseña deben estar establecidas. El usuario debe tener sus contactos cargados.
* **Flujo normal:**

  1. El usuario inicia el caso de uso Actualizar cuenta.
  2. El sistema carga y muestra las restricciones para el nombre de usuario y contraseña.
  3. El usuario carga su nuevo nombre de usuario, contraseña y correo electrónico.
  4. El usuario oprime "Actualizar".
  5. El sistema muestra "Datos válidos.".
  6. El sistema solicita confirmación.
  7. El usuario oprime "Aceptar".
  8. El sistema almacena los datos actualizados de la cuenta.
  9. El sistema muestra "Datos actualizados.".
  10. Por cada contacto conectado.

      1. El sistema muestra el nuevo nombre de usuario.
  11. Fin de caso de uso.
* **Flujos alternativos:**

  * A0: Cancelación.

    * \*) En cualquier momento antes del paso 4.
    * \*.1.1) El usuario oprime "Cancelar".
    * \*.1.2) Fin de caso de uso.
  * A1: El nombre de usuario no cumple las restricciones.

    * 5.1.1) El sistema muestra "Nombre de usuario inválido.".
    * 5.1.2) Continúa en el paso 3.
  * A2: La contraseña no cumple las restricciones.

    * 5.2.1) El sistema muestra "Contraseña inválida.".
    * 5.2.2) Continúa en el paso 3.
  * A3: El correo electrónico es inválido.

    * 5.3.1) El sistema muestra "Correo electrónico inválido.".
    * 5.3.2) Continúa en el paso 3.
  * A4: El nombre de usuario ya está en uso.

    * 5.4.1) El sistema muestra "El nombre de usuario ya está en uso.".
    * 5.4.2) Continúa en el paso 3.
  * A5: El correo electrónico ya está en uso.

    * 5.5.1) El sistema muestra "El correo electrónico ya está en uso.".
    * 5.5.2) Continúa en el paso 3.
  * A6: El usuario rechaza la confirmación.

    * 7.1.1) El usuario oprime "Rechazar".
    * 7.1.2) Fin de caso de uso.
  * A7: El usuario no modificó el nombre de usuario.

    * 10.1.1) El sistema no muestra el nuevo nombre de usuario a los contactos conectados.
    * 10.1.2) Continúa en el paso 8.
  * A8: Un contacto no se encuentra conectado.

    * 10.1.1.1) El sistema no muestra el nuevo nombre de usuario al contacto.
    * 10.1.1.2) Continúa en el próximo paso 7.1.
* **Postcondición:** El usuario actualizó los datos de su cuenta y el sistema almacenó los cambios y mostró a los contactos conectados los cambios.


* **Nombre:** Restablecer contraseña
* **Tipo de caso de uso:** Extendido
* **Descripción general:** El usuario que no recuerda la contraseña de su cuenta para iniciar sesión, la reemplaza por una nueva, comprobando que es el dueño de la cuenta mediante el envío de un código al correo electrónico asociado a la cuenta.
* **Actor principal:** Usuario
* **Actor secundario:** Sistema de correo electrónico.
* **Autor:** Odriozola, Ignacio
* **Fecha de creación:** 17/11/2026
* **Puntos de extensión:** -
* **Precondiciones:** El usuario debe tener una cuenta. El tiempo de expiración del código de restablecimiento debe estar establecido. Las restricciones para la contraseña deben estar establecidas.
* **Flujo normal:**

  1. El usuario inicia el caso de uso Restablecer contraseña.
  2. El usuario carga el correo electrónico de su cuenta.
  3. El usuario oprime "Enviar código".
  4. El sistema genera un código de restablecimiento de contraseña y lo envía al correo electrónico mediante el sistema de correo electrónico.
  5. El sistema muestra "Si el correo electrónico está registrado, se envió un código de restablecimiento válido por \[tiempo de expiración].".
  6. El usuario carga el código recibido.
  7. El usuario oprime "Verificar".
  8. El sistema muestra "Código verificado.".
  9. El sistema carga y muestra las restricciones para la contraseña.
  10. El usuario carga su nueva contraseña.
  11. El usuario oprime "Restablecer".
  12. El sistema reemplaza la contraseña del usuario almacenando la nueva.
  13. El sistema invalida el código de restablecimiento de contraseña.
  14. El sistema muestra "La contraseña fue restablecida.".
  15. Fin de caso de uso.
* **Flujos alternativos:**

  * A0: Cancelación.

    * \*) En cualquier momento antes del paso 11.
    * \*.1.1) El usuario oprime "Cancelar".
    * \*.1.2) El sistema invalida el código.
    * \*.1.3) Fin de caso de uso.
  * A1: Código incorrecto o vencido.

    * 8.1.1) El sistema muestra "Código inválido.".
    * 8.1.2) Continúa en el paso 6.
  * A2: La contraseña no cumple las restricciones.

    * 12.1.1) El sistema muestra "Contraseña inválida.".
    * 12.1.2) Continúa en el paso 10.
  * A3: No existe una cuenta con el correo electrónico ingresado.

    * 4.1.1) El sistema no envía nada al correo electrónico.
    * 4.1.2) Continúa en el paso 5.
* **Postcondición:** El usuario restableció su contraseña y el sistema almacenó su nueva contraseña.


* **Nombre:** Registrar cuenta
* **Tipo de caso de uso:** Base
* **Descripción general:** El usuario registra una nueva cuenta para autenticarse y acceder a la aplicación.
* **Actor principal:** Usuario
* **Actor secundario:** -
* **Autor:** Odriozola, Ignacio
* **Fecha de creación:** 17/11/2026
* **Puntos de extensión:** -
* **Precondiciones:** Las restricciones para el nombre de usuario y contraseña deben estar establecidas.
* **Flujo normal:**

  1. El usuario inicia el caso de uso Registrar cuenta.
  2. El sistema carga y muestra las restricciones para el nombre de usuario y contraseña.
  3. El usuario carga su nombre de usuario, contraseña y correo electrónico.
  4. El usuario oprime "Registrar".
  5. El sistema almacena la cuenta nueva.
  6. El sistema registra al usuario como conectado.
  7. El sistema muestra el menú principal.
  8. Fin de caso de uso.
* **Flujos alternativos:**

  1. A0: Cancelación.

     * \*) En cualquier momento antes del paso 4.
     * \*.1.1) El usuario cambia de interfaz.
     * \*.1.2) Fin de caso de uso.
  2. A1: El nombre de usuario no cumple las restricciones.

     * 5.1.1) El sistema muestra "Nombre de usuario inválido.".
     * 5.1.2) Continúa en el paso 3.
  3. A2: La contraseña no cumple las restricciones.

     * 5.2.1) El sistema muestra "Contraseña inválida.".
     * 5.2.2) Continúa en el paso 3.
  4. A3: El correo electrónico es inválido.

     * 5.3.1) El sistema muestra "Correo electrónico inválido.".
     * 5.3.2) Continúa en el paso 3.
  5. A4: El nombre de usuario ya está en uso.

     * 5.4.1) El sistema muestra "El nombre de usuario ya está en uso.".
     * 5.4.2) Continúa en el paso 3.
  6. A5: El correo electrónico ya está en uso.

     * 5.5.1) El sistema muestra "El correo electrónico ya está en uso.".
     * 5.5.2) Continúa en el paso 3.
* **Postcondición:** El usuario creó una cuenta nueva y accedió a la aplicación y el sistema almacenó la cuenta y registró al usuario como conectado.


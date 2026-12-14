* **Nombre:** Iniciar sesión
* **Tipo de caso de uso:** Base
* **Descripción general:** El usuario ingresa los datos de su cuenta para autenticarse y acceder a la aplicación.
* **Actor principal:** Usuario
* **Actor secundario:** -
* **Autor:** Odriozola, Ignacio
* **Fecha de creación:** 17/11/2026
* **Puntos de extensión:** Recuperar nombre de usuario, Restablecer contraseña.
* **Precondiciones:** El usuario tiene que tener una cuenta creada.
* **Flujo normal:**

  1. El usuario inicia el caso de uso Iniciar sesión.
  2. El usuario carga su nombre de usuario y contraseña.
  3. El usuario oprime "Iniciar sesión".
  4. El sistema registra al usuario como conectado.
  5. Por cada contacto conectado del usuario.

     1. El sistema muestra la conexión del usuario.
  6. El sistema muestra el menú principal.
  7. Fin de caso de uso.
* **Flujos alternativos:**

  * A0: Cancelación.

    * \*) En cualquier momento antes del paso 3.
    * \*.1.1) El usuario cambia de interfaz.
    * \*.1.2) Fin de caso de uso.
  * A1: Nombre de usuario y/o contraseña incorrectos (credenciales inválidas).

    * 4.1.1) El sistema muestra "Nombre de usuario y/o contraseña incorrectos".
    * 4.1.2) Continúa en el paso 2.
  * A2: Un usuario ya está conectado con esa cuenta.

    * 4.2.1) El sistema muestra "El usuario ya está conectado".
    * 4.2.2) Continúa en el paso 2.
  * A3: El usuario olvidó su nombre de usuario.

    * 2.1.1) El usuario oprime "Recuperar nombre de usuario.".
    * 2.1.2) El usuario se extiende al caso de uso Recuperar nombre de usuario.
  * A4: El usuario olvidó su contraseña.

    * 2.2.1) El usuario oprime "Restablecer contraseña.".
    * 2.2.2) El usuario se extiende al caso de uso Restablecer contraseña.
  * A5: Un contacto no se encuentra conectado.

    * 5.1.1.1) El sistema no muestra la conexión del usuario.
    * 5.1.1.2) Continúa en el próximo paso 6.1.
* **Postcondición:** El usuario accedió a la aplicación con su cuenta y el sistema registró al usuario como conectado y mostró su conexión a sus contactos.


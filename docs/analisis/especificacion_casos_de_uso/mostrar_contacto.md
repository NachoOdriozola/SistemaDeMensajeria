* **Nombre:** Mostrar contacto
* **Tipo de caso de uso:** Base
* **Descripción general:** El usuario observa todos sus contactos, incluso los que se encuentran desconectados.
* **Actor principal:** Usuario
* **Actor secundario:** Contacto del usuario
* **Autor:** Odriozola, Ignacio
* **Fecha de creación:** 20/11/2026
* **Puntos de extensión:** -
* **Precondiciones:** El usuario debe estar autenticado.
* **Flujo normal:**

  1. El usuario inicia el caso de uso Mostrar contactos.
  2. El sistema carga y muestra todos los contactos del usuario.
  3. El usuario los observa.
  4. Fin de caso de uso.
* **Flujos alternativos:**

  * A0: Cancelación.

    * \*) En cualquier momento antes del paso 3.
    * \*.1.1) El usuario no observa los contactos.
    * \*.1.2) Fin de caso de uso.
  * A1: El usuario no tiene contactos.

    * 2.1.1) El sistema muestra "No tenés contactos.".
    * 2.1.2) Fin de caso de uso.
  * A2: Un contacto cambia de estado en tiempo real.

    * 2.2.1) El sistema muestra el cambio de estado de conexión del contacto.
    * 2.2.2) Continúa en el paso 3.
* **Postcondición:** El sistema mostró los contactos, incluso los cambios en estados de conexión en tiempo real, y el usuario los observó.


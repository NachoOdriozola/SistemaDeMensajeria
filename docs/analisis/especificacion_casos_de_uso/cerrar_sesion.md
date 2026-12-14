* **Nombre:** Cerrar sesión
* **Tipo de caso de uso:** Base
* **Descripción general:** El usuario cierra la sesión activa y cambia a las interfaces de autenticación.
* **Actor principal:** Usuario
* **Actor secundario:** -
* **Autor:** Odriozola, Ignacio
* **Fecha de creación:** 17/11/2026
* **Puntos de extensión:** -
* **Precondiciones:** El usuario debe estar autenticado. Los contactos del usuario deben estar cargados.
* **Flujo normal:**

  1. El usuario inicia el caso de uso Cerrar sesión.
  2. El usuario oprime "Cerrar sesión".
  3. El sistema solicita confirmación.
  4. El usuario oprime "Aceptar".
  5. El sistema registra al usuario como desconectado.
  6. Por cada contacto conectado:

     1. El sistema muestra su desconexión.
  5. El sistema muestra la interfaz de autenticación.
  6. Fin de caso de uso.
* **Flujos alternativos:**

  * A0: Cancelación.

    * \*) En cualquier momento antes del paso 2.
    * \*.1.1) El usuario cambia de interfaz.
    * \*.1.2) Fin de caso de uso.
  * A1: El usuario rechaza la confirmación.

    * 4.1.1) El usuario oprime "Rechazar".
    * 4.1.2) Fin de caso de uso.
  * A2: Un contacto no se encuentra conectado.

    * 6.1.1.1) El sistema no muestra su desconexión al contacto.
    * 6.1.1.2) Continúa en el próximo paso 6.1.
* **Postcondición:** El usuario cerro su sesión activa y el sistema desautenticó al usuario y mostró a sus contactos conectados su desconexión.


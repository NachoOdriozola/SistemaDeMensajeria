* **Nombre:** Eliminar cuenta
* **Tipo de caso de uso:** Base
* **Descripción general:** El usuario elimina su cuenta y cambia a la interfaz de autenticación.
* **Actor principal:** Usuario
* **Actor secundario:** -
* **Autor:** Odriozola, Ignacio
* **Fecha de creación:** 17/11/2026
* **Puntos de extensión:** -
* **Precondiciones:** El usuario debe estar autenticado.
* **Flujo normal:**

  1. El usuario inicia el caso de uso Eliminar cuenta.
  2. El usuario oprime "Eliminar cuenta".
  3. El sistema solicita confirmación.
  4. El usuario oprime "Aceptar".
  5. El sistema elimina la cuenta del usuario junto con sus relaciones de contacto, solicitudes de contacto y mensajes.
  6. Por cada contacto conectado:

     1. El sistema muestra los contactos actualizados (sin el usuario que eliminó la cuenta).
  5. El sistema muestra las interfaces de autenticación.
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

    * 6.1.1.1) El sistema no muestra los contactos actualizados.
    * 6.1.1.2) Continúa en el próximo paso 6.1.
* **Postcondición:** El usuario eliminó su cuenta y el sistema la borró junto a sus relaciones de contacto, mensajes y solicitudes de contacto. Además, el sistema mostró a los contactos su eliminación.


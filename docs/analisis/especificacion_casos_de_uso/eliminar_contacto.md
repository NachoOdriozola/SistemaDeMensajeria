* **Nombre:** Eliminar contacto
* **Tipo de caso de uso:** Base
* **Descripción general:** El usuario elimina un contacto. El contacto puede no estar conectado.
* **Actor principal:** Usuario
* **Actor secundario:** -
* **Autor:** Odriozola, Ignacio
* **Fecha de creación:** 17/11/2026
* **Puntos de extensión:** -
* **Precondiciones:** El usuario debe estar autenticado. El usuario debe tener una relación de contacto con el usuario. El usuario tiene los contactos cargados.
* **Flujo normal:**

  1. El usuario inicia el caso de uso Eliminar contacto.
  2. El usuario selecciona el contacto que quiere eliminar.
  3. El sistema muestra la vista de conversación con el contacto seleccionado.
  4. El usuario oprime "Eliminar contacto".
  5. El sistema solicita confirmación.
  6. El usuario oprime "Aceptar".
  7. El sistema elimina la relación de contacto con todos los mensajes intercambiados.
  8. El sistema muestra los contactos actualizados (sin el contacto eliminado) al usuario.
  9. El sistema muestra los contactos actualizados (sin el contacto que lo eliminó) al contacto eliminado.
  10. Fin de caso de uso.
* **Flujos alternativos:**

  * A0: Cancelación.

    * \*) En cualquier momento antes del paso 4.
    * \*.1.1) El usuario cambia de contacto o de interfaz.
    * \*.1.2) Fin de caso de uso.
  * A1: El usuario rechaza la confirmación.

    * 6.1.1) El usuario oprime "Rechazar".
    * 6.1.2) Fin de caso de uso.
  * A2: El contacto no se encuentra conectado.

    * 9.1.1) El sistema no muestra los contactos actualizados.
    * 9.1.2) Continúa en el paso 10.
* **Postcondición:** El usuario eliminó el contacto y el sistema borró la relación de contacto con todos sus mensajes y mostró los contactos actualizados.


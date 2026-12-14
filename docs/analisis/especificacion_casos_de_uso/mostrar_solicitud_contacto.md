* **Nombre:** Mostrar solicitud de contacto
* **Tipo de caso de uso:** Base/Include
* **Descripción general:** El usuario observa todas las solicitudes de contacto recibidas.
* **Actor principal:** Usuario
* **Actor secundario:** Usuario externo
* **Autor:** Odriozola, Ignacio
* **Fecha de creación:** 20/11/2026
* **Puntos de extensión:** -
* **Precondiciones:** El usuario debe estar autenticado.
* **Flujo normal:**

  1. El usuario inicia el caso de uso Mostrar solicitudes de contacto.
  2. El sistema carga y muestra las solicitudes de contacto recibidas.
  3. El usuario las observa.
  4. Fin de caso de uso.
* **Flujos alternativos:**

  * A0: Cancelación.

    * \*) En cualquier momento antes del paso 3.
    * \*.1.1) El usuario oprime "Cancelar".
    * \*.1.2) Fin de caso de uso.
  * A1: El usuario no tiene solicitudes de contacto recibidas.

    * 2.1.1) El sistema muestra "No recibiste solicitudes de contacto".
    * 2.1.2) Fin de caso de uso.
  * A2: El usuario recibe una solicitud de contacto en tiempo real.

    * 2.2.1) El sistema muestra la nueva solicitud de contacto recibida.
    * 2.2.2) Continúa en el paso 3.
* **Postcondición:** El sistema mostró las solicitudes de contacto, incluso las recibidas en tiempo real, y el usuario las observó.


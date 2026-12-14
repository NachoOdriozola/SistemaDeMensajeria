* **Nombre:** Configurar aplicación
* **Tipo de caso de uso:** Base
* **Descripción general:** El usuario configura aspectos de la interfaz gráfica de la aplicación. Las configuraciones se almacenan localmente.
* **Actor principal:** Usuario
* **Actor secundario:** -
* **Autor:** Odriozola, Ignacio
* **Fecha de creación:** 17/11/2026
* **Puntos de extensión:** -
* **Precondiciones:** El usuario debe estar autenticado.
* **Flujo normal:**

  1. El usuario inicia el caso de uso Configurar aplicación.
  2. El sistema carga y muestra las opciones de configuración.
  3. El usuario modifica las opciones de configuración.
  4. El usuario oprime "Confirmar".
  5. El sistema muestra la aplicación con los nuevos cambios.
  6. El sistema almacena la nueva configuración.
  7. Fin de caso de uso.
* **Flujos alternativos:**

  * A0: Cancelación.

    * \*) En cualquier momento antes del paso 4.
    * \*.1.1) El usuario oprime "Cancelar".
    * \*.1.2) Fin de caso de uso.
* **Postcondición:** El usuario configuró la aplicación y el sistema mostró y almacenó las modificaciones.


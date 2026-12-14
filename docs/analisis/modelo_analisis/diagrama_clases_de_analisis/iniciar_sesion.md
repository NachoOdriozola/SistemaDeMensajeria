```mermaid

classDiagram
direction LR


class InterfazIniciarSesion {<<Interfaz>>}
class MenuPrincipal {<<Interfaz>>}
class ContactoConectado {<<Interfaz>>}
class RecuperarNombreUsuario {<<Interfaz>>}
class RestablecerContrasenia {<<Interfaz>>}

class ControlIniciarSesion {<<Control>>}

class Usuario {<<Entidad>>}
class Contacto {<<Entidad>>}


InterfazIniciarSesion <--> ControlIniciarSesion
MenuPrincipal <-- ControlIniciarSesion
ContactoConectado <-- ControlIniciarSesion
RecuperarNombreUsuario <-- ControlIniciarSesion
RestablecerContrasenia <-- ControlIniciarSesion

ControlIniciarSesion --> ControlIniciarSesion

ControlIniciarSesion <--> Usuario
ControlIniciarSesion <--> Contacto

```


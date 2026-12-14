```mermaid

classDiagram
direction LR


class InterfazCerrarSesion {<<Interfaz>>}
class ContactoDelUsuario {<<Interfaz>>}
class InterfazAutenticacion {<<Interfaz>>}

class ControlCerrarSesion {<<Control>>}

class Usuario {<<Entidad>>}


InterfazCerrarSesion --> ControlCerrarSesion
ContactoDelUsuario <-- ControlCerrarSesion
InterfazAutenticacion <-- ControlCerrarSesion

ControlCerrarSesion --> Usuario

```
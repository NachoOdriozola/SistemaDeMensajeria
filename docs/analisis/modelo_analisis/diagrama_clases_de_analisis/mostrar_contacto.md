```mermaid

classDiagram
direction LR

class InterfazMostrarContacto {<<Interfaz>>}
class ContactoConectado {<<Interfaz>>}

class ControlMostrarContacto {<<Control>>}

class Contacto {<<Entidad>>}


InterfazMostrarContacto <--> ControlMostrarContacto
ContactoConectado --> ControlMostrarContacto

ControlMostrarContacto --> ControlMostrarContacto

ControlMostrarContacto <--> Contacto

```
```mermaid

classDiagram
direction LR


class InterfazLeerConversacion {<<Interfaz>>}
class ContactoSeleccionado {<<Interfaz>>}

class ControlLeerConversacion {<<Control>>}

class Mensaje {<<Entidad>>}


InterfazLeerConversacion <--> ControlLeerConversacion
ContactoSeleccionado --> ControlLeerConversacion

ControlLeerConversacion --> ControlLeerConversacion

ControlLeerConversacion <--> Mensaje

```
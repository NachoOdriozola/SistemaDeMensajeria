```mermaid

classDiagram
direction LR


class InterfazEliminarContacto {<<Interfaz>>}
class ContactoEliminado {<<Interfaz>>}

class ControlEliminarContacto {<<Control>>}

class Contacto {<<Entidad>>}
class Mensaje {<<Entidad>>}


InterfazEliminarContacto <--> ControlEliminarContacto
ContactoEliminado <-- ControlEliminarContacto

ControlEliminarContacto --> Contacto
ControlEliminarContacto --> Mensaje

```
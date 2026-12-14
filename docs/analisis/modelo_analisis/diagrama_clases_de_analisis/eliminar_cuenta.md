```mermaid

classDiagram
direction LR


class InterfazEliminarCuenta {<<Interfaz>>}
class ContactoDelUsuario {<<Interfaz>>}
class InterfazAutenticacion {<<Interfaz>>}

class ControlEliminarCuenta {<<Control>>}

class Usuario {<<Entidad>>}
class Contacto {<<Entidad>>}
class Mensaje {<<Entidad>>}
class SolicitudContacto {<<Entidad>>}


InterfazEliminarCuenta --> ControlEliminarCuenta
ContactoDelUsuario <-- ControlEliminarCuenta
InterfazAutenticacion <-- ControlEliminarCuenta

ControlEliminarCuenta --> Usuario
ControlEliminarCuenta --> Contacto
ControlEliminarCuenta --> Mensaje
ControlEliminarCuenta --> SolicitudContacto

```
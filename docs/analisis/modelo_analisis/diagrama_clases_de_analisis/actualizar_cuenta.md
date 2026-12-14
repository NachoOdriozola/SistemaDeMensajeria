```mermaid

classDiagram
direction LR


class InterfazActualizarCuenta {<<Interfaz>>}
class ContactoDelUsuario {<<Interfaz>>}

class ControlActualizarCuenta {<<Control>>}

class Usuario {<<Entidad>>}
class RestriccionesNombreYContrasenia {<<Entidad>>}


InterfazActualizarCuenta <--> ControlActualizarCuenta
ContactoDelUsuario <-- ControlActualizarCuenta

ControlActualizarCuenta --> ControlActualizarCuenta

ControlActualizarCuenta <--> Usuario
ControlActualizarCuenta <--> RestriccionesNombreYContrasenia

```
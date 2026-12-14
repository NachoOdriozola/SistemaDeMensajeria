```mermaid

classDiagram
direction LR


class InterfazRegistrarCuenta {<<Interfaz>>}
class MenuPrincipal {<<Interfaz>>}

class ControlRegistrarCuenta {<<Control>>}

class Usuario {<<Entidad>>}
class RestriccionesNombreYContrasenia {<<Entidad>>}


InterfazRegistrarCuenta <--> ControlRegistrarCuenta
MenuPrincipal <-- ControlRegistrarCuenta

ControlRegistrarCuenta --> ControlRegistrarCuenta

ControlRegistrarCuenta <--> Usuario
ControlRegistrarCuenta <--> RestriccionesNombreYContrasenia

```
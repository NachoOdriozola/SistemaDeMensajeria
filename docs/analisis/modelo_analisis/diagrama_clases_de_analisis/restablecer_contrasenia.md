```mermaid

classDiagram
direction LR


class InterfazRestablecerContrasenia {<<Interfaz>>}
class SistemaCorreoElectronico {<<Interfaz>>}

class ControlRestablecerContrasenia {<<Control>>}

class Usuario {<<Entidad>>}
class RestriccionesContrasenia {<<Entidad>>}
class tiempoExpiracionCodigoRestablecimiento {<<Entidad>>}


InterfazRestablecerContrasenia <--> ControlRestablecerContrasenia
SistemaCorreoElectronico <-- ControlRestablecerContrasenia

ControlRestablecerContrasenia --> ControlRestablecerContrasenia

ControlRestablecerContrasenia <--> Usuario
ControlRestablecerContrasenia <--> RestriccionesContrasenia
ControlRestablecerContrasenia <--> tiempoExpiracionCodigoRestablecimiento

```
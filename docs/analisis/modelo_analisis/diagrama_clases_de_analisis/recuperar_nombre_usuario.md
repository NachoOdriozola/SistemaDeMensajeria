```mermaid

classDiagram
direction LR


class InterfazRecuperarNombreUsuario {<<Interfaz>>}
class SistemaCorreoElectronico {<<Interfaz>>}

class ControlRecuperarNombreUsuario {<<Control>>}

class Usuario {<<Entidad>>}


InterfazRecuperarNombreUsuario <--> ControlRecuperarNombreUsuario
SistemaCorreoElectronico <-- ControlRecuperarNombreUsuario

ControlRecuperarNombreUsuario <--> Usuario

```
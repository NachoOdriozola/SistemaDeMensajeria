```mermaid

classDiagram
direction LR


class InterfazEnviarSolicitudContacto {<<Interfaz>>}
class UsuarioDestinatario {<<Interfaz>>}

class ControlEnviarSolicitudContacto {<<Control>>}

class Usuario {<<Entidad>>}
class SolicitudContacto {<<Entidad>>}


InterfazEnviarSolicitudContacto <--> ControlEnviarSolicitudContacto
UsuarioDestinatario <-- ControlEnviarSolicitudContacto

ControlEnviarSolicitudContacto --> ControlEnviarSolicitudContacto

ControlEnviarSolicitudContacto <--> Usuario
ControlEnviarSolicitudContacto <--> SolicitudContacto

```

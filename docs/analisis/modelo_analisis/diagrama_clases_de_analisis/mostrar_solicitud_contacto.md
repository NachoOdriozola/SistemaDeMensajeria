```mermaid

classDiagram
direction LR


class InterfazMostrarSolicitudContacto {<<Interfaz>>}
class UsuarioExterno {<<Interfaz>>}

class ControlMostrarSolicitudContacto {<<Control>>}

class SolicitudContacto {<<Entidad>>}


InterfazMostrarSolicitudContacto <--> ControlMostrarSolicitudContacto
UsuarioExterno --> ControlMostrarSolicitudContacto

ControlMostrarSolicitudContacto --> ControlMostrarSolicitudContacto

ControlMostrarSolicitudContacto <--> SolicitudContacto

```
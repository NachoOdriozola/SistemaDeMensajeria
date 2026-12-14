```mermaid

classDiagram
direction LR


class InterfazResponderSolicitudContacto {<<Interfaz>>}
class UsuarioEmisorSolicitudContacto {<<Interfaz>>}

class ControlResponderSolicitudContacto {<<Control>>}

class Contacto {<<Entidad>>}
class SolicitudContacto {<<Entidad>>}


InterfazResponderSolicitudContacto <--> ControlResponderSolicitudContacto
UsuarioEmisorSolicitudContacto <-- ControlResponderSolicitudContacto

ControlResponderSolicitudContacto --> ControlResponderSolicitudContacto

ControlResponderSolicitudContacto --> Contacto
ControlResponderSolicitudContacto --> SolicitudContacto

```
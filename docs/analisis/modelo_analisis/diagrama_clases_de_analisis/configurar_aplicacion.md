```mermaid

classDiagram
direction LR


class InterfazConfigurarAplicacion {<<Interfaz>>}

class ControlConfigurarAplicacion {<<Control>>}

class Configuracion {<<Entidad>>}


InterfazConfigurarAplicacion <--> ControlConfigurarAplicacion

ControlConfigurarAplicacion <--> Configuracion


```
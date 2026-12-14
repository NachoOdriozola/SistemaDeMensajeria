```mermaid
classDiagram
direction LR

class InterfazEnviarMensaje {<<Interfaz>>}
class UsuarioReceptor {<<Interfaz>>}

class ControlEnviarMensaje {<<Control>>}

class Mensaje {<<Entidad>>}

InterfazEnviarMensaje <--> ControlEnviarMensaje
UsuarioReceptor <-- ControlEnviarMensaje

ControlEnviarMensaje --> ControlEnviarMensaje

ControlEnviarMensaje --> Mensaje

```
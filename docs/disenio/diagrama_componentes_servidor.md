```mermaid

---
title: Diagrama de componentes del servidor
---

flowchart TB


subgraph Aplicacion[Aplicación]
    Servidor
end

subgraph Logica[Lógica]
    Comunicación
    Servicios
end

subgraph Plataforma
    Seniales[Señales]
end

subgraph Infraestructura
    Intercambio
    RegistroClientesConectados[Registro de clientes conectados]
    BaseDeDatos[Base de datos]
end

subgraph EstructurasDatos[Estructuras de datos]
    TablaHash[Tabla hash]
    ListaDoble[Lista doble]
    Cola
end

subgraph RedProtocolo[Red y protocolo]
    Cliente
    Sockets
    Frame
    Mensajes
end

subgraph Aclaraciones
    include@{ shape: text, label: "A --> B significa: A incluye a B" }
    profundidadInclude@{ shape: text, label: "Si A incluye a B, A incluye todo lo que B incluye" }
end

subgraph Transversales
    A@{ shape: text, label: "Cualquier módulo puede usarlos" }
    Logs
    Constantes
end


Main --> Servidor
Servidor --> Comunicación
Servidor --> Servicios
Servidor --> Seniales
Comunicación --> Cola
Comunicación --> Intercambio
Comunicación --> RegistroClientesConectados
Servicios --> Intercambio
Servicios --> RegistroClientesConectados
Servicios --> BaseDeDatos
Intercambio --> Cliente
RegistroClientesConectados --> Cliente
RegistroClientesConectados --> TablaHash
TablaHash --> ListaDoble
Cliente --> Sockets
Sockets --> Frame
Frame --> Mensajes

```
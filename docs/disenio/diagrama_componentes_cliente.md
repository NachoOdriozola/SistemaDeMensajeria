```mermaid

---
title: Diagrama de componentes del cliente
---

flowchart TB


subgraph Aplicacion[Aplicación]
    Cliente
end

subgraph InterfacesGraficas[Interfaces gráficas]
    multiplesInterfaces@{ shape: text, label: "El subgrafo representa a cada interfaz gráfica distinta con su propio módulo de acción, actualizar, renderizar, recursos y controlador" }
    InterfazGrafica[Interfaz gráfica]
    Accion["Acción"]
    Actualizar
    Renderizar
    Recursos
end

subgraph ControladorInterfazGrafica[Controlador de la interfaz gráfica]
    Controlador
end

subgraph Logica[Lógica]
    Comunicacion[Comunicación]
    EstadoLocal[Estado local]
end

subgraph RedProtocolo[Red y protocolo]
    Sockets
    Frame
    Mensajes
end

subgraph EstructurasDatos[Estructuras de datos]
    ListaDoble[Lista doble]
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


Main --> Cliente
Cliente --> Comunicacion
Cliente --> EstadoLocal
Cliente --> InterfazGrafica
EstadoLocal --> ListaDoble
InterfazGrafica --> Accion
InterfazGrafica --> Actualizar
InterfazGrafica --> Renderizar
InterfazGrafica --> Recursos
InterfazGrafica --> Controlador
Controlador --> EstadoLocal
Controlador --> Comunicacion
Comunicacion --> Sockets
Sockets --> Frame
Frame --> Mensajes

```
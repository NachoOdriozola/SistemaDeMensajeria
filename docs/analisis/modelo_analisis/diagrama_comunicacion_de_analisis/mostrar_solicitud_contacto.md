```mermaid

sequenceDiagram
autonumber


actor usuario as Usuario

participant interfazMostrarSolicitudContacto@{ "type" : "boundary" } as Interfaz mostrar solicitud de contacto
participant usuarioExterno@{ "type" : "boundary" } as Usuario externo

participant controlMostrarSolicitudContacto@{ "type" : "control" } as Control mostrar solicitud de contacto

participant solicitudContacto@{ "type" : "entity" } as Solicitud de contacto


#1
usuario ->> interfazMostrarSolicitudContacto: iniciarMostrarSolicitudesContacto()
interfazMostrarSolicitudContacto ->> controlMostrarSolicitudContacto: iniciar()

#2
controlMostrarSolicitudContacto ->> solicitudContacto: buscarSolicitudesContacto(usuarioAutenticado)
solicitudContacto -->> controlMostrarSolicitudContacto: solicitudesContacto

controlMostrarSolicitudContacto ->> controlMostrarSolicitudContacto: verificarExistenciaSolicitudesContacto(solicitudesContacto)
break A1 - El usuario no tiene solicitudes de contacto recibidas
    controlMostrarSolicitudContacto -->> interfazMostrarSolicitudContacto: mostrarError("No recibiste solicitudes de contacto")
end

opt A2 - El usuario recibe una solicitud de contacto en tiempo real
    usuarioExterno ->> controlMostrarSolicitudContacto: enviarSolicitudContacto(usuarioSolContacto)
    controlMostrarSolicitudContacto -->> interfazMostrarSolicitudContacto: mostrarSolicitudContactoRecibida(usuarioSolContacto)
end

controlMostrarSolicitudContacto -->> interfazMostrarSolicitudContacto: mostrarSolicitudesContacto(solicitudesContacto)

```
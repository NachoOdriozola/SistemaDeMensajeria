```mermaid

sequenceDiagram
autonumber


actor usuario as Usuario

participant interfazResponderSolicitudContacto@{ "type" : "boundary" } as Interfaz responder solicitud de contacto
participant usuarioEmisorSolicitud@{ "type" : "boundary" } as Usuario emisor de la solicitud de contacto

participant controlResponderSolicitudContacto@{ "type" : "control" } as Control responder solicitud de contacto

participant contacto@{ "type" : "entity" } as Contacto
participant solicitudContacto@{ "type" : "entity" } as Solicitud de contacto 


#1
usuario ->> interfazResponderSolicitudContacto: iniciarResponderSolicitudesContacto()

#2
interfazResponderSolicitudContacto ->> controlResponderSolicitudContacto: iniciar()
controlResponderSolicitudContacto ->> controlResponderSolicitudContacto: iniciarMostrarSolicitudContacto()

#3
loop Por cada solicitud de contacto recibida
    #1
    controlResponderSolicitudContacto ->> controlResponderSolicitudContacto: verificarHaySolicitudesContacto()
    break A1 - El usuario no tiene solicitudes de contacto para procesar
        controlResponderSolicitudContacto -->> interfazResponderSolicitudContacto: mostrarError("No recibiste solicitudes de contacto")
    end

    alt A2 - El usuario rechaza una solicitud de contacto
        usuario ->> interfazResponderSolicitudContacto: oprimirRechazar()
        interfazResponderSolicitudContacto ->> controlResponderSolicitudContacto: rechazarSolicitudContacto(usuarioEmisorSolicitudContacto)
    else
        usuario ->> interfazResponderSolicitudContacto: oprimirAceptar()
        interfazResponderSolicitudContacto ->> controlResponderSolicitudContacto: aceptarSolicitudContacto(usuarioEmisorSolicitudContacto)

        #2
        controlResponderSolicitudContacto ->> contacto: almacenarContacto(usuarioAutenticado, usuarioEmisorSolicitudContacto)

        #3
        controlResponderSolicitudContacto -->> interfazResponderSolicitudContacto: mostrarNuevoContacto(usuarioEmisorSolicitudContacto)

        #4
        controlResponderSolicitudContacto ->> controlResponderSolicitudContacto: verificarConexion(usuarioEmisorSolicitudContacto)
        opt !A3 - El usuario emisor de la solicitud de contacto está conectado
            controlResponderSolicitudContacto ->> usuarioEmisorSolicitud: notificarYMostrarNuevoContacto(usuarioAutenticado)
        end
    end

    #5
    controlResponderSolicitudContacto ->> solicitudContacto: eliminarSolicitudContacto(usuarioAutenticado, usuarioEmisorSolicitudContacto)

    #5
    controlResponderSolicitudContacto -->> interfazResponderSolicitudContacto: dejarMostrarSolicitudContacto()
end

```
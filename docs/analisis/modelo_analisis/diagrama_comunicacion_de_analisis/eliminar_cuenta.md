```mermaid

sequenceDiagram
autonumber


actor usuario as Usuario

participant interfazEliminarCuenta@{ "type" : "boundary" } as Interfaz eliminar cuenta
participant interfazAutenticacion@{ "type" : "boundary" } as Interfaz autenticación
participant contactoConectado@{ "type" : "boundary" } as Contacto conectado

participant controlEliminarCuenta@{ "type" : "control" } as Control eliminar cuenta

participant entidadUsuario@{ "type" : "entity" } as Usuario
participant contacto@{ "type" : "entity" } as Contacto
participant mensaje@{ "type" : "entity" } as Mensaje
participant solicitudContacto@{ "type" : "entity" } as Solicitud de contacto


#1
usuario ->> interfazEliminarCuenta: iniciarEliminarCuenta()

#2
usuario ->> interfazEliminarCuenta: oprimirEliminarCuenta()
interfazEliminarCuenta ->> controlEliminarCuenta: eliminarCuenta()

#3
controlEliminarCuenta -->> interfazEliminarCuenta: requerirConfirmacion()

#4
break A1 - El usuario rechaza la confirmación
    usuario ->> interfazEliminarCuenta: oprimirRechazar()
    interfazEliminarCuenta ->> controlEliminarCuenta: rechazarConfirmacion()
end

usuario ->> interfazEliminarCuenta: oprimirAceptar()
interfazEliminarCuenta ->> controlEliminarCuenta: aceptarConfirmacion()

#5
controlEliminarCuenta ->> mensaje: eliminarMensajes(usuarioAutenticado)
controlEliminarCuenta ->> contacto: eliminarRelacionesContactos(usuarioAutenticado)
controlEliminarCuenta ->> solicitudContacto: eliminarSolicitudesContacto(usuarioAutenticado)
controlEliminarCuenta ->> entidadUsuario: eliminarUsuario(usuarioAutenticado)

#6
loop Por cada contacto del usuario
    controlEliminarCuenta -> controlEliminarCuenta: verificarConexion(contactoCargado)
    opt !A2 - Si se encuentra conectado
        controlEliminarCuenta ->> contactoConectado: mostrarContactosActualizados()
    end
end

#7
controlEliminarCuenta -->> interfazAutenticacion: mostrarInterfazAutenticacion()

```
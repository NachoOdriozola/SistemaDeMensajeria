```mermaid

sequenceDiagram
autonumber


actor usuario as Usuario

participant interfazEliminarContacto@{ "type" : "boundary" } as Interfaz eliminar contacto
participant contactoEliminado@{ "type" : "boundary" } as Contacto eliminado

participant controlEliminarContacto@{ "type" : "control" } as Control eliminar contacto

participant contacto@{ "type" : "entity" } as Contacto
participant mensaje@{ "type" : "entity" } as Mensaje


#1
usuario ->> interfazEliminarContacto: iniciarEliminarContacto()

#2
usuario ->> interfazEliminarContacto: seleccionarContacto(contacto)
interfazEliminarContacto ->> controlEliminarContacto: seleccionarContacto(contacto)

#3
controlEliminarContacto -->> interfazEliminarContacto: mostrarVistaConversacion()

#4
usuario ->> interfazEliminarContacto: oprimirEliminarContacto()
interfazEliminarContacto ->> controlEliminarContacto: eliminarContacto()

#5
controlEliminarContacto -->> interfazEliminarContacto: requerirConfirmacion()

#6
break A1 - El usuario rechaza la confirmación
    usuario ->> interfazEliminarContacto: oprimirRechazar()
    interfazEliminarContacto ->> controlEliminarContacto: rechazarConfirmacion()
end

usuario ->> interfazEliminarContacto: oprimirAceptar()
interfazEliminarContacto ->> controlEliminarContacto: aceptarConfirmacion()

#7
controlEliminarContacto ->> mensaje: eliminarMensajes(usuarioAutenticado, contacto)
controlEliminarContacto ->> contacto: eliminarRelacionContacto(usuarioAutenticado, contacto)

#8
controlEliminarContacto -->> interfazEliminarContacto: mostrarContactosActualizados()

#9
controlEliminarContacto -> controlEliminarContacto: verificarConexionContacto(contacto)
opt !A2 - Si el contacto se encuentra conectado
    controlEliminarContacto ->> contactoEliminado: mostrarContactosActualizados()
end

```
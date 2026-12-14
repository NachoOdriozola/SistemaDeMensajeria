```mermaid

sequenceDiagram
autonumber


actor usuario as Usuario

participant interfazLeerConversacion@{ "type" : "boundary" } as Interfaz leer conversación
participant contactoSeleccionado@{ "type" : "boundary" } as Contacto seleccionado

participant controlLeerConversacion@{ "type" : "control" } as Control leer conversación

participant mensaje@{ "type" : "entity" } as Mensaje


#1
usuario ->> interfazLeerConversacion: iniciarLeerConversacion()

#2
usuario ->> interfazLeerConversacion: seleccionarContacto(contacto)

#3
interfazLeerConversacion ->> controlLeerConversacion: seleccionarContacto(contacto)
controlLeerConversacion -->> interfazLeerConversacion: mostrarVistaConversacion()

#4
controlLeerConversacion ->> mensaje: buscarMensajes(usuarioAutenticado, contacto)
mensaje -->> controlLeerConversacion: mensajes

controlLeerConversacion ->> controlLeerConversacion: verificarEnviaronMensajes(mensajes)
break A1 - La conversación no tiene ningún mensaje
    controlLeerConversacion -->> interfazLeerConversacion: mostrarError("No se intercambiaron mensajes")
    note over controlLeerConversacion, interfazLeerConversacion: 
end

controlLeerConversacion -->> interfazLeerConversacion: mostrarMensajes(mensajes)

opt A2 - Llega un mensaje nuevo mientras el usuario tiene abierto el chat con el contacto
    contactoSeleccionado ->> controlLeerConversacion: enviarMensaje(mensaje)
    controlLeerConversacion -->> interfazLeerConversacion: mostrarMensajeRecibido(mensaje)
end

#5
usuario ->> interfazLeerConversacion: leerMensajes()

````
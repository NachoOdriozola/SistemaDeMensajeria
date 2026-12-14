```mermaid

sequenceDiagram
autonumber


actor usuario as Usuario

participant interfazEnviarMensaje@{ "type" : "boundary" } as Interfaz enviar mensaje
participant usuarioReceptor@{ "type" : "boundary" } as Usuario receptor

participant controlEnviarMensaje@{ "type" : "control" } as Control enviar mensaje

participant mensaje@{ "type" : "entity" } as Mensaje


#1
usuario ->> interfazEnviarMensaje: iniciarEnviarMensaje()

#2
usuario ->> interfazEnviarMensaje: seleccionarContacto(contacto)
interfazEnviarMensaje ->> controlEnviarMensaje: seleccionarContacto(contacto)

#3
controlEnviarMensaje -->> interfazEnviarMensaje: mostrarVistaConversacion()

#4
usuario ->> interfazEnviarMensaje: cargarMensaje(mensajeTexto)

#5
usuario ->> interfazEnviarMensaje: oprimirEnviar()
interfazEnviarMensaje ->> controlEnviarMensaje: enviarMensaje(mensajeTexto)

#6
controlEnviarMensaje ->> controlEnviarMensaje: verificarMensajeVacio(mensajeTexto)
break A1 - El mensaje de texto está vacío
    controlEnviarMensaje -->> interfazEnviarMensaje: mostrarMensaje("El mensaje está vacío")
    note over controlEnviarMensaje, interfazEnviarMensaje: Continúa en el número 5
end

controlEnviarMensaje ->> controlEnviarMensaje: verificarMensajeSoloEspacios(mensajeTexto)
break A2 - El mensaje de texto está compuesto únicamente por espacios
    controlEnviarMensaje -->> interfazEnviarMensaje: mostrarMensaje("El mensaje de texto contiene únicamente espacios")
    note over controlEnviarMensaje, interfazEnviarMensaje: Continúa en el número 5
end

controlEnviarMensaje ->> mensaje: almacenarMensaje(usuarioAutenticado, contacto, mensajeTexto)
controlEnviarMensaje -->> interfazEnviarMensaje: mostrarMensajeEnviado()

#7
opt !A3 - Si el contacto se encuentra conectado
    controlEnviarMensaje ->> usuarioReceptor: notificarYMostrarMensaje(mensajeTexto)
end

```
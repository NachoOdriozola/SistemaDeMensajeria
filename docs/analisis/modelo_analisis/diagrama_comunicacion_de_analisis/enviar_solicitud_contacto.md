```mermaid

sequenceDiagram
autonumber


actor usuario as Usuario

participant interfazEnviarSolicitudContacto@{ "type" : "boundary" } as Interfaz enviar solicitud de contacto
participant usuarioDestinatario@{ "type" : "boundary" } as Usuario destinatario

participant controlEnviarSolicitudContacto@{ "type" : "control" } as Control enviar solicitud de contacto

participant entidadUsuario@{ "type" : "entity" } as Usuario
participant solicitudContacto@{ "type" : "entity" } as Solicitud de contacto


#1
usuario ->> interfazEnviarSolicitudContacto: iniciarEnviarSolicitudContacto()

#2
usuario ->> interfazEnviarSolicitudContacto: cargarNombreUsuarioSolContacto(nombreUsuarioSolContacto)

#3
usuario ->> interfazEnviarSolicitudContacto: oprimirEnviar()
interfazEnviarSolicitudContacto ->> controlEnviarSolicitudContacto: enviarSolicitudContacto(nombreUsuarioSolContacto)

#4
controlEnviarSolicitudContacto ->> entidadUsuario: buscarUsuario(nombreUsuarioSolContacto)
entidadUsuario -->> controlEnviarSolicitudContacto: resultadoUsuarioSolContacto

controlEnviarSolicitudContacto ->> controlEnviarSolicitudContacto: verificarExistenciaUsuario(resultadoUsuarioSolContacto)
break A1 - El usuario al que le desea enviar una solicitud de contacto no existe
    controlEnviarSolicitudContacto -->> interfazEnviarSolicitudContacto:mostrarError("Usuario no encontrado")
    note over interfazEnviarSolicitudContacto, controlEnviarSolicitudContacto: Continúa en el número 2
end

controlEnviarSolicitudContacto ->> controlEnviarSolicitudContacto: verificarUsuarioYaEsContacto(resultadoUsuarioSolContacto, contactosCargados)
break A2 - El usuario al que le desea enviar una solicitud de contacto ya es un contacto
    controlEnviarSolicitudContacto -->> interfazEnviarSolicitudContacto:mostrarError("El usuario ya es un contacto")
    note over interfazEnviarSolicitudContacto, controlEnviarSolicitudContacto: Continúa en el número 2
end

controlEnviarSolicitudContacto ->> controlEnviarSolicitudContacto: verificarUsuarioNoEsSiMismo(resultadoUsuarioSolContacto, usuarioAutenticado)
break A3 - El usuario al que le desea enviar una solicitud de contacto es el propio usuario
    controlEnviarSolicitudContacto -->> interfazEnviarSolicitudContacto:mostrarError("No se puede enviar una solicitud de contacto a su propio usuario")
    note over interfazEnviarSolicitudContacto, controlEnviarSolicitudContacto: Continúa en el número 2
end

controlEnviarSolicitudContacto ->> solicitudContacto: buscarSolicitudContacto(usuarioAutenticado, resultadoUsuarioSolContacto)
solicitudContacto -->> controlEnviarSolicitudContacto: resultadoSolicitudContacto

controlEnviarSolicitudContacto ->> controlEnviarSolicitudContacto: verificarYaSeEnvioSolicitudContacto(resultadoSolicitudContacto)
break A4 - Ya se le envió una solicitud de contacto a ese usuario
    controlEnviarSolicitudContacto -->> interfazEnviarSolicitudContacto:mostrarError("Ya se envió una solicitud de contacto a ese usuario")
    note over interfazEnviarSolicitudContacto, controlEnviarSolicitudContacto: Continúa en el número 2
end

controlEnviarSolicitudContacto ->> controlEnviarSolicitudContacto: verificarYaSeRecibioSolicitudContacto(resultadoSolicitudContacto)
break A5 - Ya se recibió una solicitud de contacto a ese usuario
    controlEnviarSolicitudContacto -->> interfazEnviarSolicitudContacto:mostrarError("Ya se recibió una solicitud de contacto de ese usuario")
    note over interfazEnviarSolicitudContacto, controlEnviarSolicitudContacto: Continúa en el número 2
end

controlEnviarSolicitudContacto ->> solicitudContacto: almacenarSolicitudContacto(usuarioAutenticado, resultadoUsuarioSolContacto)

#5
controlEnviarSolicitudContacto ->> controlEnviarSolicitudContacto: verificarConexionUsuarioDestinatario(resultadoUsuarioSolContacto)
opt !A6 - Si el usuario destinatario se encuentra conectado
    controlEnviarSolicitudContacto ->> usuarioDestinatario: mostrarYNotificarSolicitudContacto(usuarioAutenticado)
end

#6
controlEnviarSolicitudContacto -->> interfazEnviarSolicitudContacto: mostrarMensaje("Se envió la solicitud de contacto")

```
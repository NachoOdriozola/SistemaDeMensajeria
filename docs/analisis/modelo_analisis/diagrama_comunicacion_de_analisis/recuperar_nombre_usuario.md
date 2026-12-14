```mermaid

sequenceDiagram
autonumber


actor usuario as Usuario

participant interfazRecuperarNombreUsuario@{ "type" : "boundary" } as Interfaz recuperar nombre de usuario
participant sistemaCorreoElectronico@{ "type" : "boundary" } as Sistema de correo electrónico

participant controlRecuperarNombreUsuario@{ "type" : "control" } as Control recuperar nombre de usuario

participant entidadUsuario@{ "type" : "entity" } as Usuario


#1
usuario ->> interfazRecuperarNombreUsuario: iniciarRecuperarNombreUsuario()

#2
usuario ->> interfazRecuperarNombreUsuario: cargarCorreo(correo)

#3
usuario ->> interfazRecuperarNombreUsuario: oprimirEnviar()
interfazRecuperarNombreUsuario ->> controlRecuperarNombreUsuario: recuperarNombreUsuario(correo)

#4
controlRecuperarNombreUsuario ->> entidadUsuario: buscarNombreUsuario(correo)
entidadUsuario -->> controlRecuperarNombreUsuario: nombreUsuario
controlRecuperarNombreUsuario ->> controlRecuperarNombreUsuario: verificarExistenciaUsuario(nombreUsuario)
opt !A1 - Existe una cuenta con el correo electrónico ingresado
    controlRecuperarNombreUsuario ->> sistemaCorreoElectronico: enviarNombreUsuario(correo, nombreUsuario)
end

#5
controlRecuperarNombreUsuario -->> interfazRecuperarNombreUsuario: mostrarMensaje("Si el correo electrónico está registrado, se envió el nombre de usuario")

```
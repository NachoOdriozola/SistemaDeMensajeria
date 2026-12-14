```mermaid

sequenceDiagram
autonumber


actor usuario as Usuario

participant interfazIniciarSesion@{ "type" : "boundary" } as Interfaz iniciar sesión
participant menuPrincipal@{ "type" : "boundary" } as Menú principal
participant contactoConectado@{ "type" : "boundary" } as Contacto conectado
participant recuperarNombreUsuario@{ "type" : "boundary" } as Recuperar nombre de usuario
participant restablecerContrasenia@{ "type" : "boundary" } as Restablecer contraseña

participant controlIniciarSesion@{ "type" : "control" } as Control iniciar sesión

participant entidadUsuario@{ "type" : "entity" } as Usuario
participant contacto@{ "type" : "entity" } as Contacto


#1
usuario ->> interfazIniciarSesion: iniciarIniciarSesion()

#2
break A3 - El usuario olvidó su nombre de usuario
    usuario ->> interfazIniciarSesion: oprimirRecuperarNombreUsuario()
    interfazIniciarSesion ->> controlIniciarSesion: recuperarNombreUsuario()
    controlIniciarSesion -->> recuperarNombreUsuario: mostrarRecuperarNombreUsuario()
    note over usuario, controlIniciarSesion: Se extiende al caso de uso Recuperar nombre de usuario
end

break A4 - El usuario olvidó su contraseña
    usuario ->> interfazIniciarSesion: oprimirRestablecerContrasenia()
    interfazIniciarSesion ->> controlIniciarSesion: restablecerContrasenia()
    controlIniciarSesion -->> restablecerContrasenia: mostrarRestablecerContrasenia()
    note over usuario, controlIniciarSesion: Se extiende al caso de uso Restablecer contraseña
end

usuario ->> interfazIniciarSesion: cargarDatos(nombre, contrasenia)

#3
usuario ->> interfazIniciarSesion: oprimirIniciarSesion()
interfazIniciarSesion ->> controlIniciarSesion: iniciarSesion(nombre, contrasenia)

#4
controlIniciarSesion ->> entidadUsuario: buscarUsuario(nombre)
entidadUsuario -->> controlIniciarSesion: resultadoUsuario

controlIniciarSesion ->> controlIniciarSesion: verificarUsuario(resultadoUsuario, nombre, contrasenia)
break A1 - Nombre de usuario y/o contraseña incorrectos (credenciales inválidas)
    controlIniciarSesion -->> interfazIniciarSesion: mostrarError("Nombre de usuario y/o contraseña incorrectos")
    note over controlIniciarSesion, interfazIniciarSesion: Continúa en el número 2
end

controlIniciarSesion ->> controlIniciarSesion: verificarConexion(resultadoUsuario)
break A2 - Un usuario ya está conectado con esa cuenta
    controlIniciarSesion -->> interfazIniciarSesion: mostrarError("El usuario ya está conectado")
    note over controlIniciarSesion, interfazIniciarSesion: Continúa en el número 2
end

controlIniciarSesion ->> entidadUsuario: marcarConectado(resultadoUsuario)

#5
controlIniciarSesion ->> contacto: buscarContactos(resultadoUsuario)
contacto -->> controlIniciarSesion: contactos
loop Por cada contacto del usuario
    controlIniciarSesion ->> controlIniciarSesion: verificarConexion(contacto)
    opt !A3 - Si se encuentra conectado
        controlIniciarSesion ->> contactoConectado: mostrarConexionUsuario(resultadoUsuario)
    end
end

#6
controlIniciarSesion -->> menuPrincipal: mostrarMenuPrincipal()

```
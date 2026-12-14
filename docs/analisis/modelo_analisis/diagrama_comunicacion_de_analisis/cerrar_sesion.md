```mermaid

sequenceDiagram
autonumber


actor usuario as Usuario

participant interfazCerrarSesion@{ "type" : "boundary" } as Interfaz cerrar sesión
participant interfazAutenticacion@{ "type" : "boundary" } as Interfaz autenticación
participant contactoConectado@{ "type" : "boundary" } as Contacto conectado

participant controlCerrarSesion@{ "type" : "control" } as Control cerrar sesión

participant entidadUsuario@{ "type" : "entity" } as Usuario


#1
usuario ->> interfazCerrarSesion: iniciarCerrarSesion()

#2
usuario ->> interfazCerrarSesion: oprimirCerrarSesion()
interfazCerrarSesion ->> controlCerrarSesion: cerrarSesion()

#3
controlCerrarSesion -->> interfazCerrarSesion: requerirConfirmacion()

#4
break A1 - El usuario rechaza la confirmación
    usuario ->> interfazCerrarSesion: oprimirRechazar()
    interfazCerrarSesion ->> controlCerrarSesion: rechazarConfirmacion()
end

usuario ->> interfazCerrarSesion: oprimirAceptar()
interfazCerrarSesion ->> controlCerrarSesion: aceptarConfirmacion()

#5
controlCerrarSesion ->> entidadUsuario: marcarDesconectado(usuarioAutenticado)

#6
loop Por cada contacto del usuario
    controlCerrarSesion -> controlCerrarSesion: verificarConexion(contactoCargado)
    opt !A2 - Si se encuentra conectado
        controlCerrarSesion ->> contactoConectado: mostrarDesconexionDelUsuario(usuarioAutenticado)
    end
end

#7
controlCerrarSesion -->> interfazAutenticacion: mostrarInterfazAutenticacion()

```
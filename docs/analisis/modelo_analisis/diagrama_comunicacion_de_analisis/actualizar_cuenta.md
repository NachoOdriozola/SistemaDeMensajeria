```mermaid

sequenceDiagram
autonumber


actor usuario as Usuario

participant interfazActualizarCuenta@{ "type" : "boundary" } as Interfaz actualizar cuenta
participant contactoConectado@{ "type" : "boundary" } as Contacto conectado

participant controlActualizarCuenta@{ "type" : "control" } as Control actualizar cuenta

participant restriccionesNombreYContrasenia@{ "type" : "entity" } as Restricciones de nombre y contraseña
participant entidadUsuario@{ "type" : "entity" } as Usuario


#1
usuario ->> interfazActualizarCuenta: iniciarActualizarCuenta()
interfazActualizarCuenta ->> controlActualizarCuenta: iniciar()

#2
controlActualizarCuenta ->> restriccionesNombreYContrasenia: obtenerRestricciones()
restriccionesNombreYContrasenia -->> controlActualizarCuenta: restricciones
controlActualizarCuenta -->> interfazActualizarCuenta: mostrarRestricciones(restricciones)

#3
usuario ->> interfazActualizarCuenta: cargarDatos(nombre, contrasenia, correo)

#4
usuario ->> interfazActualizarCuenta: oprimirActualizar()
interfazActualizarCuenta ->> controlActualizarCuenta: actualizarDatos(nombre, contrasenia, correo)

#5
controlActualizarCuenta ->> controlActualizarCuenta: verificarRestriccionesNombre(nombre, restricciones)
break A1 - Nombre no cumple restricciones
    controlActualizarCuenta -->> interfazActualizarCuenta: mostrarError("Nombre de usuario inválido")
    note over controlActualizarCuenta, interfazActualizarCuenta: Continúa en el número 6
end

controlActualizarCuenta ->> controlActualizarCuenta: verificarRestriccionesContrasenia(contrasenia, restricciones)
break A2 - Contraseña no cumple restricciones 
    controlActualizarCuenta -->> interfazActualizarCuenta: mostrarError("Contraseña inválida")
    note over controlActualizarCuenta, interfazActualizarCuenta: Continúa en el número 6
end

controlActualizarCuenta ->> controlActualizarCuenta: verificarFormatoCorreo(correo)
break A3 - Correo inválido
    controlActualizarCuenta -->> interfazActualizarCuenta: mostrarError("Correo electrónico inválido")
    note over controlActualizarCuenta, interfazActualizarCuenta: Continúa en el número 6
end

controlActualizarCuenta ->> entidadUsuario: buscarUsuario(nombre)
entidadUsuario -->> controlActualizarCuenta: resultadoUsuario

controlActualizarCuenta ->> controlActualizarCuenta: existeUsuarioConNombre(resultadoUsuario, nombre)
break A4 - Nombre ya está en uso
    controlActualizarCuenta -->> interfazActualizarCuenta: mostrarError("El nombre de usuario ya está en uso")
    note over controlActualizarCuenta, interfazActualizarCuenta: Continúa en el número 6
end

controlActualizarCuenta ->> entidadUsuario: buscarUsuario(correo)
entidadUsuario -->> controlActualizarCuenta: resultadoUsuario

controlActualizarCuenta ->> controlActualizarCuenta: existeUsuarioConCorreo(resultadoUsuario, correo)
break A5 - Correo electrónico ya está en uso
    controlActualizarCuenta -->> interfazActualizarCuenta: mostrarError("El correo electrónico ya está en uso")
    note over controlActualizarCuenta, interfazActualizarCuenta: Continúa en el número 6
end

controlActualizarCuenta -->> interfazActualizarCuenta: mostrarMensaje("Datos válidos.")

#6
controlActualizarCuenta -->> interfazActualizarCuenta: requerirConfirmacion()

#7
break A6 - El usuario rechaza la confirmación
    usuario ->> interfazActualizarCuenta: oprimirRechazar()
    interfazActualizarCuenta ->> controlActualizarCuenta: rechazarConfirmacion()
end

usuario ->> interfazActualizarCuenta: oprimirAceptar()
interfazActualizarCuenta ->> controlActualizarCuenta: aceptarConfirmacion()

#8
controlActualizarCuenta ->> entidadUsuario: actualizarCuenta(nombre, contrasenia, correo)

#9
controlActualizarCuenta -->> interfazActualizarCuenta: mostrarMensaje("Datos actualizados")

#10
controlActualizarCuenta -> controlActualizarCuenta: verificarModificacionNombreUsuario(nombre)
opt !A7 - El usuario modificó su nombre
    loop Por cada contacto del usuario
        controlActualizarCuenta -> controlActualizarCuenta: verificarConexion(contactoCargado)
        opt !A8 - Si se encuentra conectado
            controlActualizarCuenta ->> contactoConectado: mostrarNuevoNombreDelUsuario(usuarioAutenticado, nombreNuevo)
        end
    end
end

```
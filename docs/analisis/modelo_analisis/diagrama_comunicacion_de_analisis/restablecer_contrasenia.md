```mermaid

sequenceDiagram
autonumber


actor usuario as Usuario

participant interfazRestablecerContrasenia@{ "type" : "boundary" } as Interfaz restablecer contraseña
participant sistemaCorreoElectronico@{ "type" : "boundary" } as Sistema de correo electrónico

participant controlRestablecerContrasenia@{ "type" : "control" } as Control restablecer contraseña

participant entidadUsuario@{ "type" : "entity" } as Usuario
participant restriccionesContrasenia@{ "type" : "entity" } as Restricciones de contraseña
participant tiempoExpiracionCodigoRestablecimiento @{ "type" : "entity" } as Tiempo de expiración del código de restablecimiento


#1
usuario ->> interfazRestablecerContrasenia: iniciarRestablecerContrasenia()

#2
usuario ->> interfazRestablecerContrasenia: cargarCorreo(correo)

#3
usuario ->> interfazRestablecerContrasenia: enviarCodigo()
interfazRestablecerContrasenia ->> controlRestablecerContrasenia: restablecerContrasenia(correo)

#4
controlRestablecerContrasenia ->> controlRestablecerContrasenia: generarCodigo()
controlRestablecerContrasenia -->> controlRestablecerContrasenia: codigoGenerado

controlRestablecerContrasenia ->> entidadUsuario: buscarNombreUsuario(correo)
entidadUsuario -->> controlRestablecerContrasenia: nombreUsuario

controlRestablecerContrasenia ->> controlRestablecerContrasenia: verificarExistenciaUsuario(nombreUsuario)

opt !A3 - Existe una cuenta con el correo electrónico ingresado
    controlRestablecerContrasenia ->> sistemaCorreoElectronico: enviarCodigo(correo, codigoGenerado)
    controlRestablecerContrasenia ->> tiempoExpiracionCodigoRestablecimiento: obtenerTiempoExpiracionCodigo()
    tiempoExpiracionCodigoRestablecimiento -->> controlRestablecerContrasenia: tiempoExpiracionCodigo
end

#5
controlRestablecerContrasenia -->> interfazRestablecerContrasenia: mostrarMensaje("Si el correo electrónico está registrado, se envió un código de restablecimiento válido por [tiempo de expiración]", tiempoExpiracionCodigo)

#6
usuario ->> interfazRestablecerContrasenia: ingresarCodigo(codigoIngresado)

#7
usuario ->> interfazRestablecerContrasenia: oprimirVerificar()
interfazRestablecerContrasenia ->> controlRestablecerContrasenia: verificarCodigo(codigoIngresado)

#8
controlRestablecerContrasenia ->> controlRestablecerContrasenia: verificarCodigo(codigoGenerado, codigoIngresado)
break A1 - Código incorrecto o vencido.
    controlRestablecerContrasenia -->> interfazRestablecerContrasenia: mostrarError("Código inválido")
    note over controlRestablecerContrasenia, interfazRestablecerContrasenia: Continúa en el número 14
end
controlRestablecerContrasenia -->> interfazRestablecerContrasenia: mostrarMensaje("Código verificado")

#9
controlRestablecerContrasenia ->> restriccionesContrasenia: obtenerRestricciones()
restriccionesContrasenia -->> controlRestablecerContrasenia: restricciones
controlRestablecerContrasenia -->> interfazRestablecerContrasenia: mostrarRestricciones(restricciones)

#10
usuario ->> interfazRestablecerContrasenia: cargarContrasenia(contrasenia)

#11
usuario ->> interfazRestablecerContrasenia: oprimirRestablecer()
interfazRestablecerContrasenia ->> controlRestablecerContrasenia: restablecerContrasenia(contrasenia)

#12
controlRestablecerContrasenia ->> controlRestablecerContrasenia: verificarRestriccionesContrasenia(restricciones, contrasenia)
break A2 - La contraseña no cumple las restricciones
    controlRestablecerContrasenia -->> interfazRestablecerContrasenia: mostrarError("Contraseña inválida")
    note over controlRestablecerContrasenia, interfazRestablecerContrasenia: Continúa en el número 23
end
controlRestablecerContrasenia ->> entidadUsuario: actualizarContrasenia(nombreUsuario, contrasenia)

#13
controlRestablecerContrasenia ->> controlRestablecerContrasenia: invalidarCodigo(codigoGenerado)

#14
controlRestablecerContrasenia -->> interfazRestablecerContrasenia: mostrarMensaje("La contraseña fue restablecida")

```
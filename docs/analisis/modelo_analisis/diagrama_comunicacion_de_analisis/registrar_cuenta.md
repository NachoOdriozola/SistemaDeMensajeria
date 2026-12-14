```mermaid

sequenceDiagram
autonumber


actor usuario as Usuario

participant interfazRegistrarCuenta@{ "type" : "boundary" } as Interfaz registrar cuenta
participant menuPrincipal@{ "type" : "boundary" } as Menú principal

participant controlRegistrarCuenta@{ "type" : "control" } as Control registrar cuenta

participant restriccionesNombreYContrasenia@{ "type" : "entity" } as Restricciones de nombre y contrasenia
participant entidadUsuario@{ "type" : "entity" } as Usuario


#1
usuario ->> interfazRegistrarCuenta: iniciarRegistrarCuenta()
interfazRegistrarCuenta ->> controlRegistrarCuenta: iniciar()

#2
controlRegistrarCuenta ->> restriccionesNombreYContrasenia: obtenerRestricciones()
restriccionesNombreYContrasenia -->> controlRegistrarCuenta: restricciones
controlRegistrarCuenta -->> interfazRegistrarCuenta: mostrarRestricciones(restricciones)

#3
usuario ->> interfazRegistrarCuenta: cargarDatos(nombre, contrasenia, correo)

#4
usuario ->> interfazRegistrarCuenta: oprimirRegistrar()
interfazRegistrarCuenta ->> controlRegistrarCuenta: registrar(nombre, contrasenia, correo)

#5
controlRegistrarCuenta ->> controlRegistrarCuenta: verificarRestriccionesNombre(nombre)
break A1 - Nombre no cumple restricciones
    controlRegistrarCuenta -->> interfazRegistrarCuenta: mostrar("Nombre de usuario inválido")
    note over controlRegistrarCuenta, interfazRegistrarCuenta: Continúa en el paso 6
end

controlRegistrarCuenta ->> controlRegistrarCuenta: verificarRestriccionesContrasenia(contrasenia)
break A2 - Contraseña no cumple restricciones
    controlRegistrarCuenta -->> interfazRegistrarCuenta: mostrar("Contraseña inválida")
    note over controlRegistrarCuenta, interfazRegistrarCuenta: Continúa en el paso 6
end

controlRegistrarCuenta ->> controlRegistrarCuenta: verificarFormatoCorreo(correo)
break A3 - Correo inválido
    controlRegistrarCuenta -->> interfazRegistrarCuenta: mostrar("Correo electrónico inválido")
    note over controlRegistrarCuenta, interfazRegistrarCuenta: Continúa en el paso 6
end

controlRegistrarCuenta ->> entidadUsuario: buscarUsuario(nombre)
entidadUsuario -->> controlRegistrarCuenta: resultadoUsuario

controlRegistrarCuenta ->> controlRegistrarCuenta: existeUsuarioConNombre(resultadoUsuario, nombre)
break A4 - Nombre ya está en uso
    controlRegistrarCuenta -->> interfazRegistrarCuenta: mostrar("El nombre de usuario ya está en uso")
    note over controlRegistrarCuenta, interfazRegistrarCuenta: Continúa en el paso 6
end

controlRegistrarCuenta ->> entidadUsuario: buscarUsuario(correo)
entidadUsuario -->> controlRegistrarCuenta: resultadoUsuario

controlRegistrarCuenta ->> controlRegistrarCuenta: existeUsuarioConCorreo(correo)
break A5 - Correo electrónico ya está en uso
    controlRegistrarCuenta -->> interfazRegistrarCuenta: mostrar("El correo electrónico ya está en uso")
    note over controlRegistrarCuenta, interfazRegistrarCuenta: Continúa en el paso 6
end

controlRegistrarCuenta ->> entidadUsuario: crearCuenta(nombre, contrasenia, correo)
entidadUsuario -->> controlRegistrarCuenta: usuario

#6
controlRegistrarCuenta ->> entidadUsuario: marcarConectado(usuario)

#7
controlRegistrarCuenta  -->> menuPrincipal: mostrarMenuPrincipal()

```
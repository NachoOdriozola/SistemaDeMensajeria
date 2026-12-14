```mermaid
usecase-beta
direction LR

actor Usuario ("Usuario")

systemBoundary "Sistema de mensajería"
    iniciarSesion ("Iniciar sesión")
    recuperarNombre ("Recuperar nombre de usuario")
    restablecerContrasenia ("Restablecer contraseña")
    registrarCuenta ("Registrar cuenta")
    actualizarCuenta ("Actualizar cuenta")
    cerrarSesion ("Cerrar sesión")
    eliminarCuenta ("Eliminar cuenta")
    enviarSolicitudContacto ("Enviar solicitud de contacto")
    mostrarSolicitudContacto ("Mostrar solicitud de contacto")
    responderSolicitudContacto ("Responder solicitud de contacto")
    eliminarContacto ("Eliminar contacto")
    enviarMensaje ("Enviar mensaje")
    mostrarContacto ("Mostrar contacto")
    leerConversacion ("Leer conversación")
    configurarAplicacion ("Configurar aplicación")
end

Usuario --> iniciarSesion
recuperarNombre ..> : extend iniciarSesion
restablecerContrasenia ..> : extend iniciarSesion
Usuario --> registrarCuenta
Usuario --> actualizarCuenta
Usuario --> cerrarSesion
Usuario --> eliminarCuenta
Usuario --> enviarSolicitudContacto
Usuario --> mostrarSolicitudContacto
responderSolicitudContacto ..> : include mostrarSolicitudContacto
Usuario --> responderSolicitudContacto
Usuario --> eliminarContacto
Usuario --> enviarMensaje
Usuario --> mostrarContacto
Usuario --> leerConversacion
Usuario --> configurarAplicacion
```





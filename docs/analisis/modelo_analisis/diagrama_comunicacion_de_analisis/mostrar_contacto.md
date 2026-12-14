```mermaid

sequenceDiagram
autonumber


actor usuario as Usuario

participant interfazMostrarContacto@{ "type" : "boundary" } as Interfaz mostrar contacto
participant contactoConectado@{ "type" : "boundary" } as Contacto conectado

participant controlMostrarContacto@{ "type" : "control" } as Control mostrar contacto

participant contacto@{ "type" : "entity" } as Contacto


#1
usuario ->> interfazMostrarContacto: iniciarMostrarContacto()
interfazMostrarContacto ->> controlMostrarContacto: iniciar()

#2
controlMostrarContacto ->> contacto: buscarContactos(usuarioAutenticado)
contacto -->> controlMostrarContacto: contactos

controlMostrarContacto ->> controlMostrarContacto: verificarExistenciaContactos(contactos)
break A1 - El usuario no tiene contactos
    controlMostrarContacto -->> interfazMostrarContacto: mostrarError("No tenés contactos")
end

opt A2 - Un contacto cambia de estado en tiempo real
    contactoConectado ->> controlMostrarContacto: cambiarEstadoConexion(contacto)
    controlMostrarContacto -->> interfazMostrarContacto: mostrarCambioEstadoConexion(contacto)
end

controlMostrarContacto -->> interfazMostrarContacto: mostrarContactos(contactos)

```
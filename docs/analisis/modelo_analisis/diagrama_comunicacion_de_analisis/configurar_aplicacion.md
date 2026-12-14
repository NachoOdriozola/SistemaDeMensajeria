```mermaid

sequenceDiagram
autonumber


actor usuario as Usuario

participant interfazConfigurarAplicacion@{ "type" : "boundary" } as Interfaz configurar aplicación

participant controlConfigurarAplicacion@{ "type" : "control" } as Control configurar aplicación

participant configuracion@{ "type" : "entity" } as Configuración


#1
usuario ->> interfazConfigurarAplicacion: iniciarConfigurarAplicacion()
interfazConfigurarAplicacion ->> controlConfigurarAplicacion: iniciar()

#2
controlConfigurarAplicacion ->> configuracion: obtenerConfiguraciones()
configuracion -->> controlConfigurarAplicacion: configuraciones
controlConfigurarAplicacion -->> interfazConfigurarAplicacion: mostrarConfiguraciones(configuraciones)

#3
usuario ->> interfazConfigurarAplicacion: modificarConfiguraciones(configuraciones)

#4
usuario ->> interfazConfigurarAplicacion: oprimirConfirmar()
interfazConfigurarAplicacion ->> controlConfigurarAplicacion: confirmarModificaciones(configuraciones)

#5
controlConfigurarAplicacion -->> interfazConfigurarAplicacion: mostrarConfiguracionesAplicadas()

#6
controlConfigurarAplicacion ->> configuracion: almacenarConfiguraciones(configuraciones)


````
```mermaid
erDiagram

USUARIO {
    int id PK "Autoincremental"
    varchar(25) nombre UK
    varchar(128) hashContrasenia
    varchar(128) correoElectronico UK
}

MENSAJE {
    int id PK "Autoincremental"
    varchar(750) texto
    int idEmisor FK
    int idReceptor FK
}

SOLICITUD_CONTACTO {
    int idEmisor PK, FK
    int idReceptor PK, FK
}

CONTACTO {
    int idUsuario1 PK, FK
    int idUsuario2 PK, FK
}

USUARIO ||--o{ MENSAJE : Envía
USUARIO ||--o{ MENSAJE : Recibe

USUARIO ||--o{ SOLICITUD_CONTACTO: Envía
USUARIO ||--o{ SOLICITUD_CONTACTO: Recibe

USUARIO ||--o{ CONTACTO: Tiene
USUARIO ||--o{ CONTACTO: LoTienenComo

```
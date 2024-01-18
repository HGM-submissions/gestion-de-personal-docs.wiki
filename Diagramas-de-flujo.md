```mermaid
graph LR
    A(Inicio) --> B(Registro de Personal)
    B --> C(Verificación de Requisitos)
    C -->|Datos Validados| D(Gestión de Cuadros de Turnos)
    C -->|Datos Inválidos| E(Notificar y Solicitar Corrección)
    E --> B
    D --> F(Gestión de Roles y Permisos)
    F --> G(Generación de Reportes)
    G -->|Reportes para Administración| H(Administrador)
    G -->|Reportes para RH| I(Personal de RH)
    G -->|Reportes para Empleados| J(Empleado)
    H --> K(Monitorizar y Tomar Decisiones)
    I --> L(Actualizar Información del Personal)
    J --> M(Actualizar Perfil Personal)
    K -->|Nuevos Datos| B
    L -->|Nuevos Datos| C
    M -->|Nuevos Datos| D
    D --> N(Notificaciones de Turnos)
    N -->|Turno Asignado| J
    N -->|Turno Modificado| J
    J -->|Solicitud de Cambio de Turno| D
    F -->|Asignar Nuevos Roles/Permisos| J

```

* [[D. F. Registro de Personal]]
* [[D. F. Verificación de Requisitos]]
* [[D. F. Cuadro de Turnos]]
* [[D. F. Reportes]]
* [[D. F. Roles y Permisos]]

***

<¬ _**Volver a [[Diseño del Sistema]]**_

***

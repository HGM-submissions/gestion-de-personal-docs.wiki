```mermaid
graph TD
    A(Inicio) -->|Nuevo empleado| B(Registro de Empleado)
    B --> C{¿Información Completa?}
    C -->|Sí| D(Auditoría de Registro)
    C -->|No| E(Solicitar Información Adicional)
    E --> B
    D --> F(Asignar Rol y Permisos)
    F --> G(Categorizar por Especialidad)
    G --> H(Notificar al Empleado)
    H --> I(Agregar a Cuadros de Turnos)
    I --> J(Registro Completado)
    J --> K[Fin]

style A fill:#f96,stroke:#333,stroke-width:2px
style K fill:#f96,stroke:#333,stroke-width:2px

```

***

<¬ _**Volver a [[Diagramas de flujo]]**_

***

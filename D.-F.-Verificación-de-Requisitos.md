```mermaid
graph TD
    A(Inicio) -->|Datos ingresados por el empleado| B(Verificación Automática)
    B --> C{¿Datos Válidos?}
    C -->|Sí| D[Fin: Datos Aceptados]
    C -->|No| E{¿Requiere Verificación Manual?}
    E -->|Sí| F(Solicitar Documentación Adicional al Empleado)
    E -->|No| G(Notificar al Empleado para Corrección)
    F --> H(Revisión Manual por Personal de RH)
    G --> I(Empleado Corrige Datos)
    H --> J{¿Datos Ahora Válidos?}
    J -->|Sí| D
    J -->|No| F
    I --> B
    B -.-> K{¿Datos Completos?}
    K -.->|No| L(Alerta: Datos Incompletos)
    K -.->|Sí| M(Actualizar Estado de Verificación)
    M -.-> D
```

***

<¬ _**Volver a [[Diagramas de flujo]]**_

***

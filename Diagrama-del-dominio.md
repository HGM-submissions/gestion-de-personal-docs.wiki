### Mermaid

```mermaid

classDiagram
    class Empleado {
      +String id
      +String nombre
      +String email
      +Date fechaContratacion
      +Departamento departamento
      +Rol rol
      +Turno[] turnos
      +ActualizarInformacion()
      +AsignarTurno()
    }
    class Departamento {
      +String id
      +String nombre
      +Empleado[] empleados
    }
    class Turno {
      +String id
      +DateTime inicio
      +DateTime fin
      +Empleado empleado
    }
    class Rol {
      +String id
      +String nombre
      +Permiso[] permisos
    }
    class RegistroAuditoria {
      +String id
      +DateTime fechaCambio
      +String detalleCambio
      +Empleado empleado
    }
    Empleado "1" -- "*" Departamento : contiene
    Empleado "1" -- "*" Turno : asignado
    Empleado "1" -- "*" Rol : tiene
    Empleado "1" -- "*" RegistroAuditoria : audita


```

***
### PlantUML

![Diagrama UML](https://www.plantuml.com/plantuml/png/bL8zJyD03DtpAwnCVAW3QwTMmC26IZV4uERSOkdEhdpE0kA_emjDL1ArLQSupoz-VizPP4VpDaMe002QY3d3Szf7mg3mtO40zszkB3lWC094qyPe1592ZZtsX4wmfUOJ7rNSqB5XbQ5BUpJ7HE8AuUYb9wmqWkamRTsQwFi7U7dc7bqstcBaBxGNsQgbJkBcTcXdtWbQz-q1_JboUxJ3rOuFIPMLw53cYK0HFZUvHBJcHC323Ui4thACzGQrYLW9x4eJhsI9S_6m_wkc5bQqu-ocopQmgp5UjjDV7TE6TKGEv1WZ3RsBtePU_L33R0RrNVt_RdDeL9n9w2I_dA4GiViTWfuabWZdS7xOD90vOAcngXOaeKsn-WK0)

[Ver Diagrama y Código](https://www.plantuml.com/plantuml/umla/bL8zJyD03DtpAwnCVAW3QwTMmC26IZV4uERSOkdEhdpE0kA_emjDL1ArLQSupoz-VizPP4VpDaMe002QY3d3Szf7mg3mtO40zszkB3lWC094qyPe1592ZZtsX4wmfUOJ7rNSqB5XbQ5BUpJ7HE8AuUYb9wmqWkamRTsQwFi7U7dc7bqstcBaBxGNsQgbJkBcTcXdtWbQz-q1_JboUxJ3rOuFIPMLw53cYK0HFZUvHBJcHC323Ui4thACzGQrYLW9x4eJhsI9S_6m_wkc5bQqu-ocopQmgp5UjjDV7TE6TKGEv1WZ3RsBtePU_L33R0RrNVt_RdDeL9n9w2I_dA4GiViTWfuabWZdS7xOD90vOAcngXOaeKsn-WK0)


***

<¬ _**Volver a [[Diseño del Sistema]]**_

***


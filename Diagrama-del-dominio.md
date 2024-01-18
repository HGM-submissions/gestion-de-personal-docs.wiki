### Mermaid

```mermaid

classDiagram
    class Empleado {
      +int id
      +string nombre
      +string apellido
      +string email
      +string telefono
      +date fechaNacimiento
      +date fechaContratacion
      +string direccion
      +Documento[] documentos
      +Certificacion[] certificaciones
      +Turno[] turnos
      +Rol rol
      +Departamento departamento
      +actualizarDatos()
      +subirDocumento()
      +solicitarCambioTurno()
    }

    class Departamento {
      +int id
      +string nombre
      +Empleado[] empleados
    }

    class Turno {
      +int id
      +date fecha
      +time horaInicio
      +time horaFin
      +Empleado asignado
    }

    class Rol {
      +int id
      +string nombre
      +Permiso[] permisos
      +asignarPermiso()
      +modificarPermiso()
    }

    class Permiso {
      +int id
      +string nombre
      +string descripcion
    }

    class Certificacion {
      +int id
      +string descripcion
      +date fechaObtencion
      +date fechaCaducidad
    }

    class Documento {
      +int id
      +string tipo
      +string nombre
      +byte[] contenido
    }

    class RegistroAuditoria {
      +int id
      +date fechaCambio
      +string detalleCambio
      +Empleado empleado
    }

    class Especialidad {
      +int id
      +string nombre
    }

    Empleado "1" -- "*" Departamento : contiene
    Empleado "1" -- "*" Turno : asignado
    Empleado "1" -- "*" Rol : tiene
    Empleado "1" -- "*" Certificacion : posee
    Empleado "1" -- "*" Documento : adjunta
    Empleado "1" -- "*" RegistroAuditoria : audita
    Rol "1" -- "*" Permiso : otorga
    Departamento "1" -- "*" Especialidad : agrupa



```

***
### PlantUML

![Diagrama UML](https://www.plantuml.com/plantuml/png/bL8zJyD03DtpAwnCVAW3QwTMmC26IZV4uERSOkdEhdpE0kA_emjDL1ArLQSupoz-VizPP4VpDaMe002QY3d3Szf7mg3mtO40zszkB3lWC094qyPe1592ZZtsX4wmfUOJ7rNSqB5XbQ5BUpJ7HE8AuUYb9wmqWkamRTsQwFi7U7dc7bqstcBaBxGNsQgbJkBcTcXdtWbQz-q1_JboUxJ3rOuFIPMLw53cYK0HFZUvHBJcHC323Ui4thACzGQrYLW9x4eJhsI9S_6m_wkc5bQqu-ocopQmgp5UjjDV7TE6TKGEv1WZ3RsBtePU_L33R0RrNVt_RdDeL9n9w2I_dA4GiViTWfuabWZdS7xOD90vOAcngXOaeKsn-WK0)

[Ver Diagrama y Código](https://www.plantuml.com/plantuml/umla/bL8zJyD03DtpAwnCVAW3QwTMmC26IZV4uERSOkdEhdpE0kA_emjDL1ArLQSupoz-VizPP4VpDaMe002QY3d3Szf7mg3mtO40zszkB3lWC094qyPe1592ZZtsX4wmfUOJ7rNSqB5XbQ5BUpJ7HE8AuUYb9wmqWkamRTsQwFi7U7dc7bqstcBaBxGNsQgbJkBcTcXdtWbQz-q1_JboUxJ3rOuFIPMLw53cYK0HFZUvHBJcHC323Ui4thACzGQrYLW9x4eJhsI9S_6m_wkc5bQqu-ocopQmgp5UjjDV7TE6TKGEv1WZ3RsBtePU_L33R0RrNVt_RdDeL9n9w2I_dA4GiViTWfuabWZdS7xOD90vOAcngXOaeKsn-WK0)


***

<¬ _**Volver a [[Diseño del Sistema]]**_

***


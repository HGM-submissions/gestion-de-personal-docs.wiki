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

![Diagrama UML](https://www.plantuml.com/plantuml/png/dLKzZnCn4EtpAqQf-D0LjAaEvGw91X2YGnGJUoutoFQinhC58FuxSPQrVEli7KSLU-RjU_QyP-Kw6wgDCMms000kOCvm6uT0w0L-dOi0hpaPi9ztsPJJ4PB4WzAYY0E5m5uMPOh8OL4p2dGdgK8z6i4TkNlyW8uZKx8BlRqaKpHqB6b1w5d9jVKRSMCiD5-_WP_NUUxkIOtls9sfJWZNxgd2leoQ2e6LtrhzB05KGbMY0TNmB02-sSm0T3PYu9-eDsYINxoiPnyFhFMWJLq2EpRKFSO3Ipd5tFtTcjKgFykmsUNJrUZlClVqHRVdxLoPAyQHu5uKtoTsB5tv7QUbFc3cOpejUl4ovETSwHDfv5nkD4ohQjUaeHEWcN8KNonlEzqffjP_lGPFsIaF9L0zxuFyhRDtHDtmFnwCqkNM7ltesAFlvMlcdf0s7kJHknv-69Nd8yaeyKKVwSZPLDwEdasKyUb0JQdlfc0O0ZMz9aSrnRt-RHx8COOoY7-riL9K_ksRBLnTmVRLzk6ZsvslpfHe5J-zebsD-Ygm97u7Zv8jShE3GJAjewlDHTv_7vFXAhRpgNnJrkTFok4QT7qNEn0JFKwOTZ8jkBMWi1vr772pkQRaox_F7m00)

[Ver Diagrama y Código](https://www.plantuml.com/plantuml/umla/dLKzZnCn4EtpAqQf-D0LjAaEvGw91X2YGnGJUoutoFQinhC58FuxSPQrVEli7KSLU-RjU_QyP-Kw6wgDCMms000kOCvm6uT0w0L-dOi0hpaPi9ztsPJJ4PB4WzAYY0E5m5uMPOh8OL4p2dGdgK8z6i4TkNlyW8uZKx8BlRqaKpHqB6b1w5d9jVKRSMCiD5-_WP_NUUxkIOtls9sfJWZNxgd2leoQ2e6LtrhzB05KGbMY0TNmB02-sSm0T3PYu9-eDsYINxoiPnyFhFMWJLq2EpRKFSO3Ipd5tFtTcjKgFykmsUNJrUZlClVqHRVdxLoPAyQHu5uKtoTsB5tv7QUbFc3cOpejUl4ovETSwHDfv5nkD4ohQjUaeHEWcN8KNonlEzqffjP_lGPFsIaF9L0zxuFyhRDtHDtmFnwCqkNM7ltesAFlvMlcdf0s7kJHknv-69Nd8yaeyKKVwSZPLDwEdasKyUb0JQdlfc0O0ZMz9aSrnRt-RHx8COOoY7-riL9K_ksRBLnTmVRLzk6ZsvslpfHe5J-zebsD-Ygm97u7Zv8jShE3GJAjewlDHTv_7vFXAhRpgNnJrkTFok4QT7qNEn0JFKwOTZ8jkBMWi1vr772pkQRaox_F7m00)


***

<¬ _**Volver a [[Diseño del Sistema]]**_

***


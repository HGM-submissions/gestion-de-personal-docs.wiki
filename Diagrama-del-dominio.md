```mermaid

classDiagram
  class Entidad {
    +id: int
  }

  class ValorObjeto {
    +atributo1: tipo
    +atributo2: tipo
  }

  class Agregado {
    +atributo3: tipo
    -entidad: Entidad
    -valorObjeto: ValorObjeto
  }

  Entidad --|> Agregado : Contiene
  Agregado --|> ValorObjeto : Contiene

```
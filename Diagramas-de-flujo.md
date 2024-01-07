```mermaid

graph TD

// Definición de nodos
A((Inicio)) -->|Condición 1| B[Proceso 1]
B -->|Sí| C[Proceso 2]
B -->|No| D[Proceso 3]
C -->|Condición 2| E[Proceso 4]
E -->|Sí| F[Proceso 5]
E -->|No| G[Proceso 6]
G -->|Fin| H((Fin))
D -->|Fin| H

// Conexiones adicionales
F -->|Conexión 1| H
G -->|Conexión 2| H

```
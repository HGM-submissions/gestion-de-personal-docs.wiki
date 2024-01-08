```mermaid

graph LR

    subgraph Frontend
        A[<span style="color: #333333;">ReactJS</span>] --> B[<span style="color: #333333;">TailwindCSS</span>]
    end

    subgraph Backend
        C[<span style="color: #FFFFFF;">FastAPI</span>] --> D[<span style="color: #FFFFFF;">PostgreSQL</span>]
        C --> E[<span style="color: #FFFFFF;">AWS Servicios</span>]
    end

    F[GitHub] --> A
    F --> C
    G[Usuario] --> A
    A --> C
    C --> G

    classDef aws fill:#FF9900,stroke:#FF9900,stroke-width:2px;
    classDef db fill:#336791,stroke:#336791,stroke-width:2px;
    classDef frontend fill:#61DBFB,stroke:#005D7F,stroke-width:2px;
    classDef backend fill:#009485,stroke:#004E36,stroke-width:2px;
    classDef other fill:#FF5722,stroke:#FF5722,stroke-width:2px;

    class A,B frontend;
    class C backend;
    class D db;
    class E aws;
    class F,G other;
```
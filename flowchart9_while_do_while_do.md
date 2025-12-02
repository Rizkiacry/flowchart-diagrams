```mermaid
graph LR
    A[Start] --> B[i = 2];
    B --> C{i <= 9};
    C --Y--> D[k = 6];
    D --> E{k <= 8};
    E --Y--> F[M = i * k];
    F --> G[/write M/];
    G --> H[k = k + 1];
    H --> E;
    E --N--> I[i = i + 1];
    I --> C;
    C --N--> J[End];
```
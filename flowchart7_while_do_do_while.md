```mermaid
graph LR
    A[Start] --> B[i = 2];
    B --> C{i <= 9};
    C --Y--> D[k = 6];
    D --> E[M = i * k];
    E --> F[/write M/];
    F --> G[k = k + 1];
    G --> H{k <= 8};
    H --Y--> D;
    H --N--> I[i = i + 1];
    I --> C;
    C --N--> J[End];
```
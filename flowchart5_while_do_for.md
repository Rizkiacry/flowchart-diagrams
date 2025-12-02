```mermaid
graph LR
    A[Start] --> B[i = 2];
    B --> C{i <= 9};
    C --Y--> D{For k = 6 to 8};
    D --> E[M = i * k];
    E --> F[/write M/];
    F --> G[Next k];
    G --> D;
    H[i = i + 1] --> C;
    C --N--> I[End];
```
```mermaid
graph LR
    A[Start] --> B[i = 2];
    B --> C{For k = 6 to 8};
    C --> D[M = i + k];
    D --> E[/write M/];
    E --> F[Next k];
    F --> C;
    G[i = i + 1] --> H{i <= 9};
    H --Y--> B;
    H --N--> I[End];
```
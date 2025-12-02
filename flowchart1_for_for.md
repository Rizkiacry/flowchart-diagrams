```mermaid
graph LR
    A[Start] --> B{For i = 2 to 9};
    B --> C{For k = 6 to 8};
    C --> D[M = i + k];
    D --> E[/write M/];
    E --> F[Next k];
    F --> C;
    G[Next i] --> B
    H[End]
```

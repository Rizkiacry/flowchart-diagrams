```mermaid
graph LR
    A[Start] --> B[i = 2];
    B --> C[k = 6];
    C --> D{k <= 8};
    D --Y--> E[M = i + k];
    E --> F[/write M/];
    F --> G[k = k + 1];
    G --> D;
    D --N--> H[i = i + 1];
    H --> I{i <= 9};
    I --Y--> B;
    I --N--> J[End];
```
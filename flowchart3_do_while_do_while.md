```mermaid
graph LR
    A[Start] --> B[i = 2];
    B --> C[k = 6];
    C --> D[M = i + k];
    D --> E[/write M/];
    E --> F[k = k + 1];
    F --> G{k <= 8};
    G --Y--> C;
    G --N--> H[i = i + 1];
    H --> I{i <= 9};
    I --Y--> B;
    I --N--> J[End];
```
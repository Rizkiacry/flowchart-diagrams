```mermaid
graph LR
    A[Start] --> B{For i = 2 to 9};
    B --> C[k = 6];
    C --> D[M = i + k];
    D --> E[/write M/];
    E --> F[k = k + 1];
    F --> G{k <= 8};
    G --Y--> C;
    G --N--> H[Next i];
    H --> B;
    I[End];
```
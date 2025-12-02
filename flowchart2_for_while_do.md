```mermaid
graph LR
    A[Start] --> B{For i = 2 to 9};
    B --> C[k = 6];
    C --> D{k <= 8};
    D --Y--> E[M = i * k];
    E --> F[/write M/];
    F --> G[k = k + 1];
    G --> D;
    D --N--> H[Next i];
    H --> B;
    I[End];
```
```mermaid
flowchart LR
    A[User] -->|Text input| B[ASP.NET Core MVC App]
    B -->|AnalyzeSentimentAsync| C[Azure Cognitive Services - Text Analytics]
    C -->|Scores + Overall| B
    B -->|HTML View| A
```

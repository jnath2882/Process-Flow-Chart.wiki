```mermaid
graph TD;
    A[Open QuickFit App] --> B[Login/Register];
    B -->|Success| C[Home Dashboard];
    B -->|Fail| D[Show Error & Retry];

    C --> E[Set Fitness Goals];
    C --> F[View Workout Plans];
    C --> G[Track Daily Activity];

    E --> H[AI Suggests Personalized Plan];
    H --> I[User Accepts Plan] --> J[Start Workout];
    H --> K[User Modifies Plan] --> J;

    F --> L[Select a Workout] --> J;
    G --> M[Sync with Wearables] --> N[Track Steps & Calories];

    J --> O[Workout Completed] --> P[Track Progress];
    P --> Q[Show Achievements & Stats];

    N --> P;
    Q --> C;

    %% Adding Colors to the Boxes %%
    style A fill:#ffcc00,stroke:#000,stroke-width:2px;
    style B fill:#66ccff,stroke:#000,stroke-width:2px;
    style C fill:#99ff99,stroke:#000,stroke-width:2px;
    style D fill:#ff6666,stroke:#000,stroke-width:2px;
    style E fill:#ffcc99,stroke:#000,stroke-width:2px;
    style F fill:#ff9966,stroke:#000,stroke-width:2px;
    style G fill:#ff9999,stroke:#000,stroke-width:2px;
    style H fill:#ffccff,stroke:#000,stroke-width:2px;
    style I fill:#cc99ff,stroke:#000,stroke-width:2px;
    style J fill:#ccccff,stroke:#000,stroke-width:2px;
    style K fill:#ff99cc,stroke:#000,stroke-width:2px;
    style L fill:#ffcc66,stroke:#000,stroke-width:2px;
    style M fill:#66ffcc,stroke:#000,stroke-width:2px;
    style N fill:#99ccff,stroke:#000,stroke-width:2px;
    style O fill:#ff6699,stroke:#000,stroke-width:2px;
    style P fill:#99ffcc,stroke:#000,stroke-width:2px;
    style Q fill:#66ff99,stroke:#000,stroke-width:2px;

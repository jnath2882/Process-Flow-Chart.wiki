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

# ImplantFlow End-to-End Call Graph and Data Flow

```mermaid
flowchart TD
    U[Clinician User] --> R[React Router<br/>frontend/src/App.js]

    %% Route-level pages
    R --> D[Dashboard]
    R --> N[NewCase]
    R --> C[CaseDetail]
    R --> P[PlanningWizard]
    R --> K[Checklists]
    R --> L[LearningLoop]

    %% Frontend service layer
    D --> API[frontend/src/services/api.js]
    N --> API
    C --> API
    P --> API
    K --> API
    L --> API

    %% Endpoint calls
    API --> E1[GET /api/cases]
    API --> E2[POST /api/cases]
    API --> E3[GET /api/cases/:id]
    API --> E4[PUT /api/cases/:id]
    API --> E5[DELETE /api/cases/:id]
    API --> E6[POST /api/cases/:id/analyze]
    API --> E7[PUT /api/cases/:id/checklists]
    API --> E8[POST /api/cases/:id/checklists/:phase/item]
    API --> E9[PUT /api/cases/:id/feedback]
    API --> E10[GET /api/learning/suggestions]
    API --> E11[POST /api/cases/:id/attachments]
    API --> E12[DELETE /api/cases/:id/attachments]
    API --> E13[PUT /api/cases/:id/status]

    %% Backend handlers
    E1 --> B1[get_cases]
    E2 --> B2[create_case]
    E3 --> B3[get_case]
    E4 --> B4[update_case]
    E5 --> B5[delete_case]
    E6 --> B6[analyze_case]
    E7 --> B7[update_checklist]
    E8 --> B8[add_checklist_item]
    E9 --> B9[update_feedback]
    E10 --> B10[get_learning_suggestions]
    E11 --> B11[add_attachment]
    E12 --> B12[remove_attachment]
    E13 --> B13[update_status]

    %% Planning engine internals
    B6 --> PE[calculate_risk_assessment]
    PE --> PE1[determine_primary_issue]
    PE --> PE2[expand_primary_issue]
    PE --> PE3[determine_implant_timing]
    PE --> PE4[generate_brief_rationale]

    %% Shared helpers
    B2 --> H1[get_user_custom_checklist_items]
    B10 --> H1
    B7 --> H2[get_checklist_key]
    B8 --> H2

    B2 --> TL[add_timeline_entry]
    B4 --> TL
    B6 --> TL
    B7 --> TL
    B8 --> TL
    B9 --> TL
    B11 --> TL
    B13 --> TL

    %% Data store
    B1 --> DB[(MongoDB: cases)]
    B2 --> DB
    B3 --> DB
    B4 --> DB
    B5 --> DB
    B6 --> DB
    B7 --> DB
    B8 --> DB
    B9 --> DB
    B10 --> DB
    B11 --> DB
    B12 --> DB
    B13 --> DB

    %% Core case state
    DB --> CASE[Case document<br/>planningData, riskAssessment,<br/>pre/treatment/post checklists,<br/>feedback, attachments, timeline, status]

    %% Export branch
    C --> PDF[frontend/src/services/pdfService.js]
    PDF --> DL[Generate + download PDF<br/>Dentist/Lab variants]

    %% Learning loop reinforcement
    L --> E9
    E9 --> B9
    B9 --> DB
    DB --> H1
    H1 --> B2
    B2 --> CASE
```

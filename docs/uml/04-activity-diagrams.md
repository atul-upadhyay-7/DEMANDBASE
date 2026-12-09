# Activity Diagrams - MarketPulse

## 1. Intent scoring flow (backend)

```mermaid
flowchart TD
    A([Activity event received<br/>POST /api/activities]) --> B{Payload valid?<br/>companyId, eventType,<br/>sessionId present}
    B -- No --> B1[400 validation error]
    B -- Yes --> C{Duplicate?<br/>same session + event type<br/>in time bucket}
    C -- Yes --> C1[200 already recorded<br/>score unchanged]
    C -- No --> D[Insert Activity document]
    D --> E[Sum company events x score table:<br/>home 5 · product 10 · pricing 20<br/>brochure 15 · enquiry 30 · repeat 10]
    E --> F{Raw total > 100?}
    F -- Yes --> G[Cap at 100]
    F -- No --> H[Keep total]
    G --> I{Classify}
    H --> I
    I -- "0-39" --> J[Low Intent]
    I -- "40-69" --> K[Medium Intent]
    I -- "70-100" --> L[High Intent]
    J & K --> M[Update Company.intentScore/class]
    L --> M
    M --> N{Newly entered High?}
    N -- Yes --> O[Notification Service:<br/>persist + Socket.IO push<br/>to sales/manager users]
    N -- No --> P([Done])
    O --> P
```

## 2. Lead lifecycle (state machine)

```mermaid
stateDiagram-v2
    [*] --> New : lead created (manual or enquiry form)
    New --> Contacted : rep reaches out
    Contacted --> Qualified : interest confirmed
    Qualified --> Proposal : proposal sent
    Proposal --> Negotiation : terms discussed
    Negotiation --> Converted : deal won
    Negotiation --> Lost : deal lost
    Proposal --> Lost : proposal rejected
    Contacted --> Lost : no interest
    New --> Lost : disqualified
    Converted --> [*]
    Lost --> [*]
    note right of Converted
        Counts toward campaign
        conversion rate and rep
        performance metrics
    end note
```

Every transition fires `onLeadStatusChange`, which notifies the sales manager, and updates the analytics aggregates that feed the dashboard funnel chart.

## 3. Task status flow

```mermaid
stateDiagram-v2
    [*] --> Pending : task created with due date
    Pending --> InProgress : rep starts work
    InProgress --> Completed : work done
    Pending --> Overdue : due date passed, still pending
    InProgress --> Overdue : due date passed mid-work
    Overdue --> Completed : finished late
    Completed --> [*]
```

## 4. End-to-end business flow (the demo storyline)

```mermaid
flowchart TD
    A[Admin creates users and adds companies] --> B[Contacts linked to companies]
    B --> C[Visitor browses demo ERP website]
    C --> D[Activities recorded against the company]
    D --> E[Scoring engine updates intent score]
    E --> F{High intent?}
    F -- Yes --> G[Notification to sales team]
    F -- No --> C
    G --> H[Manager assigns lead to a rep]
    H --> I[Rep works the pipeline with tasks and follow-ups]
    I --> J[Marketing manager builds campaign targeting high-intent companies]
    J --> K[Campaign accounts selected automatically by criteria]
    K --> L[Dashboards show funnel, industries, rep performance, campaign ROI]
```

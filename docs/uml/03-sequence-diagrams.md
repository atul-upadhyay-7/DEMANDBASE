# Sequence Diagrams - MarketPulse

## 1. Login and protected access (JWT)

```mermaid
sequenceDiagram
    actor U as User
    participant R as React App
    participant A as Express API
    participant M as Auth Middleware
    participant DB as MongoDB

    U->>R: Submit email + password
    R->>A: POST /api/auth/login
    A->>DB: find user by email
    DB-->>A: user record
    A->>A: bcrypt.compare(password, hash)
    alt valid credentials
        A-->>R: 200 { token (JWT), user }
        R->>R: store token, set auth context
        R->>A: GET /api/analytics/dashboard (Authorization: Bearer JWT)
        A->>M: verify token + role
        M-->>A: decoded user
        A-->>R: 200 dashboard data
    else invalid credentials
        A-->>R: 401 { message: "Invalid credentials" }
        R-->>U: error message shown
    end
    Note over R,M: Every protected route re-verifies the JWT<br/>on the backend - frontend hiding is never the guard.
```

## 2. Visitor activity → intent score → high-intent notification

The core intelligence loop of the platform.

```mermaid
sequenceDiagram
    actor V as Website Visitor
    participant D as Demo ERP Website
    participant A as Express API
    participant DG as Dedup Guard
    participant S as Intent Scoring Service
    participant DB as MongoDB
    participant N as Notification Service
    participant SO as Socket.IO
    participant R as React App (Sales/Manager)

    V->>D: Open Pricing page
    D->>A: POST /api/activities { companyId, eventType: PRICING_VISIT, page, sessionId }
    A->>DG: already processed (sessionId + eventType + bucket)?
    DG-->>A: no
    A->>DB: insert Activity
    A->>S: processActivity(activity)
    S->>DB: sum company activities x SCORE_TABLE
    S->>S: normalize to max 100, classify
    S->>DB: update Company.intentScore / intentClass
    alt score crosses into High (70-100)
        S->>N: onHighIntent(company)
        N->>DB: insert Notification records
        N->>SO: emit "notification" to relevant user rooms
        SO-->>R: live toast + notification list update
    end
    A-->>D: 201 recorded

    Note over V,D: Enquiry form submit (30 pts) can also<br/>auto-create a Lead linked to the company.
```

## 3. Campaign creation with audience targeting

```mermaid
sequenceDiagram
    actor MM as Marketing Manager
    participant R as React App
    participant A as Express API
    participant T as Campaign Targeting Service
    participant DB as MongoDB

    MM->>R: New campaign: industry=Jewellery, location=India,<br/>minIntentScore=60, size=Medium/Large
    R->>A: POST /api/campaigns (JWT + role=MARKETING_MANAGER)
    A->>A: validate payload
    A->>T: matchCompanies(criteria)
    T->>DB: companies.find({ industry, location, intentScore >= 60, size in [...] })
    DB-->>T: matching companies
    T-->>A: Company[]
    A->>DB: insert Campaign + CampaignAccount rows
    A-->>R: 201 campaign with targeted accounts
    R-->>MM: campaign detail view (targets, performance)
```

## 4. Lead assignment and status change

```mermaid
sequenceDiagram
    actor SM as Sales Manager
    actor SR as Sales Rep
    participant A as Express API
    participant N as Notification Service
    participant DB as MongoDB
    participant SO as Socket.IO

    SM->>A: POST /api/leads { companyId, contactId, assignedTo: SR }
    A->>DB: insert Lead (status: NEW)
    A->>N: onLeadAssigned(lead)
    N->>DB: Notification for SR
    N->>SO: push to SR room
    SR->>A: PUT /api/leads/:id { status: QUALIFIED, note }
    A->>A: check SR owns this lead
    A->>DB: update status, append note
    A->>N: onLeadStatusChange(lead)
    N->>DB: Notification for SM
    N->>SO: push to SM room
```

## 5. Follow-up task approaching its due date

```mermaid
sequenceDiagram
    participant J as Due-date scanner (scheduled check)
    participant DB as MongoDB
    participant N as Notification Service
    participant SO as Socket.IO
    actor SR as Sales Rep

    J->>DB: tasks.find({ status: PENDING, dueDate <= now + window })
    DB-->>J: nearing-due tasks
    loop each task
        J->>N: onTaskDueSoon(task)
        N->>DB: Notification for task.assignedTo
        N->>SO: push to assignee room
    end
    SO-->>SR: "Follow-up with ABC Jewellery is due tomorrow"
    SR->>DB: PUT /api/tasks/:id { status: COMPLETED } (after the call)
```

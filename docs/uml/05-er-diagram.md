# ER Diagram - MarketPulse MongoDB collections

Nine collections per the project brief. MongoDB is document-based, so relationships are references (ObjectId) rather than foreign keys; cardinalities below describe the intended usage.

```mermaid
erDiagram
    USERS ||--o{ LEADS : "assigned to"
    USERS ||--o{ TASKS : "owns"
    USERS ||--o{ NOTIFICATIONS : "receives"
    USERS ||--o{ CAMPAIGNS : "creates"
    COMPANIES ||--o{ CONTACTS : "employs"
    COMPANIES ||--o{ LEADS : "generates"
    COMPANIES ||--o{ ACTIVITIES : "performs"
    COMPANIES ||--o{ CAMPAIGNACCOUNTS : "targeted in"
    CONTACTS ||--o{ LEADS : "linked to"
    CAMPAIGNS ||--o{ CAMPAIGNACCOUNTS : "contains"
    LEADS ||--o{ TASKS : "followed up by"
    COMPANIES ||--o{ TASKS : "context for"

    USERS {
        ObjectId _id PK
        string name
        string email UK
        string passwordHash "bcrypt only"
        enum role "ADMIN | SALES_MANAGER | SALES_REP | MARKETING_MANAGER"
        date createdAt
    }
    COMPANIES {
        ObjectId _id PK
        string name
        string website
        string industry "indexed"
        string location "indexed"
        int employeeCount
        number annualRevenue
        enum size "Small | Medium | Large"
        enum status "Prospect | Customer | Inactive"
        int intentScore "indexed, 0-100"
        enum intentClass "Low | Medium | High"
        date createdAt
    }
    CONTACTS {
        ObjectId _id PK
        string firstName
        string lastName
        string email
        string phone
        string designation
        ObjectId companyId FK
        date createdAt
    }
    LEADS {
        ObjectId _id PK
        ObjectId companyId FK
        ObjectId contactId FK
        ObjectId assignedTo FK "users._id"
        enum status "New|Contacted|Qualified|Proposal|Negotiation|Converted|Lost"
        array notes "embedded { text, author, at }"
        date followUpDate
        date createdAt
    }
    ACTIVITIES {
        ObjectId _id PK
        ObjectId companyId FK "indexed with timestamp"
        string visitorId
        enum eventType "HOME | PRODUCT | PRICING | BROCHURE | ENQUIRY | REPEAT"
        string page
        string sessionId
        object metadata
        date timestamp
    }
    CAMPAIGNS {
        ObjectId _id PK
        string name
        string description
        string targetIndustry
        string targetLocation
        int minIntentScore
        date startDate
        date endDate
        enum status "Draft | Active | Completed"
        ObjectId createdBy FK
    }
    CAMPAIGNACCOUNTS {
        ObjectId _id PK
        ObjectId campaignId FK "unique compound with companyId"
        ObjectId companyId FK
    }
    TASKS {
        ObjectId _id PK
        string title
        ObjectId assignedTo FK
        ObjectId companyId FK "optional"
        ObjectId leadId FK "optional"
        date dueDate "indexed"
        enum status "Pending | InProgress | Completed | Overdue"
        date createdAt
    }
    NOTIFICATIONS {
        ObjectId _id PK
        ObjectId userId FK
        string type "HIGH_INTENT | LEAD_ASSIGNED | TASK_DUE | LEAD_STATUS | CAMPAIGN_TARGET"
        string message
        boolean read
        date createdAt
    }
```

## Index plan

| Collection | Index | Why |
|---|---|---|
| companies | `intentScore` (desc) | sort by intent on the listing page |
| companies | `industry`, `location`, `size`, `status` | campaign targeting + filters |
| companies | `name` (text) | debounced name search |
| activities | `{ companyId, timestamp }` | company timeline + score recomputation |
| activities | `{ sessionId, eventType, bucket }` unique | dedup guard against double processing |
| leads | `status`, `assignedTo` | rep views + funnel aggregation |
| tasks | `dueDate`, `assignedTo` | due-soon scanner + rep task list |
| notifications | `{ userId, read }` | unread badge |
| campaignAccounts | `{ campaignId, companyId }` unique | no duplicate targeting |

## Design decisions

- **References over embedding** for everything except `Lead.notes`: companies, leads and activities are all read independently and filtered across parents, which embedding would make expensive.
- **No duplication of computed values** other than the intentional `intentScore` cache on `companies`, which the scoring engine owns as the single writer.
- All schemas use Mongoose `timestamps: true` and run validation on write; ObjectId params are validated in middleware before any query.

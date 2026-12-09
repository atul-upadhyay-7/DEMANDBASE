# Class Diagram - MarketPulse domain model

Mongoose schemas (left) and the backend services that operate on them (right).

```mermaid
classDiagram
    class User {
        +ObjectId _id
        +string name
        +string email
        +string passwordHash
        +Role role
        +Date createdAt
        +verifyPassword(plain) boolean
        +toSafeJSON() object
    }
    class Role {
        <<enumeration>>
        ADMIN
        SALES_MANAGER
        SALES_REP
        MARKETING_MANAGER
    }
    class Company {
        +ObjectId _id
        +string name
        +string website
        +string industry
        +string location
        +int employeeCount
        +number annualRevenue
        +CompanySize size
        +AccountStatus status
        +int intentScore
        +IntentClass intentClass
        +Date createdAt
    }
    class Contact {
        +ObjectId _id
        +string firstName
        +string lastName
        +string email
        +string phone
        +string designation
        +ObjectId companyId
        +Date createdAt
    }
    class Lead {
        +ObjectId _id
        +ObjectId companyId
        +ObjectId contactId
        +ObjectId assignedTo
        +LeadStatus status
        +Note[] notes
        +Date followUpDate
        +Date createdAt
        +transitionStatus(next) void
    }
    class LeadStatus {
        <<enumeration>>
        NEW
        CONTACTED
        QUALIFIED
        PROPOSAL
        NEGOTIATION
        CONVERTED
        LOST
    }
    class Activity {
        +ObjectId _id
        +ObjectId companyId
        +string visitorId
        +ActivityType eventType
        +string page
        +string sessionId
        +object metadata
        +Date timestamp
    }
    class Campaign {
        +ObjectId _id
        +string name
        +string description
        +string targetIndustry
        +string targetLocation
        +int minIntentScore
        +Date startDate
        +Date endDate
        +CampaignStatus status
        +ObjectId createdBy
    }
    class CampaignAccount {
        +ObjectId _id
        +ObjectId campaignId
        +ObjectId companyId
    }
    class Task {
        +ObjectId _id
        +string title
        +ObjectId assignedTo
        +ObjectId companyId
        +ObjectId leadId
        +Date dueDate
        +TaskStatus status
        +Date createdAt
    }
    class Notification {
        +ObjectId _id
        +ObjectId userId
        +string type
        +string message
        +boolean read
        +Date createdAt
    }

    class IntentScoringService {
        +SCORE_TABLE
        +processActivity(activity) int
        +classify(score) IntentClass
        +dedupCheck(sessionId, eventType) boolean
    }
    class NotificationService {
        +onHighIntent(company) void
        +onLeadAssigned(lead) void
        +onTaskDueSoon(task) void
        +onLeadStatusChange(lead) void
        +onCampaignTargetReached(campaign) void
    }
    class AnalyticsService {
        +dashboardStats() object
        +leadsByStatus() array
        +companiesByIndustry() array
        +monthlyLeadGeneration() array
        +campaignPerformance(id) object
        +repPerformance() array
    }
    class CampaignTargetingService {
        +matchCompanies(criteria) Company[]
    }

    Company "1" --> "many" Contact
    Company "1" --> "many" Lead
    Company "1" --> "many" Activity
    Contact "1" --> "many" Lead
    User "1" --> "many" Lead : assignedTo
    User "1" --> "many" Task
    User "1" --> "many" Notification
    User "1" --> "many" Campaign : createdBy
    Campaign "1" --> "many" CampaignAccount
    Company "1" --> "many" CampaignAccount
    Lead ..> LeadStatus
    User ..> Role
    IntentScoringService ..> Activity : consumes
    IntentScoringService ..> Company : updates intentScore
    NotificationService ..> Notification : creates
    CampaignTargetingService ..> CampaignAccount : populates
    AnalyticsService ..> Activity
    AnalyticsService ..> Lead
```

## Reading notes

- `intentScore` is persisted on `Company` (denormalized cache of the scoring engine's output) so listings can sort by it without re-aggregating activities on every request; the score breakdown endpoint recomputes per-activity contributions on demand.
- `CampaignAccount` is a join collection rather than an embedded array so campaign membership can be queried from either side and indexed.
- `Lead.notes` is the only embedded array: notes are always read with their lead and never independently.

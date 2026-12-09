# Use Case Diagram - MarketPulse

Actors: the four application roles plus the anonymous **Website Visitor** on the demo ERP website (their activity feeds the system without an account).

```mermaid
flowchart LR
    admin(["Admin"])
    sm(["Sales Manager"])
    sr(["Sales Representative"])
    mm(["Marketing Manager"])
    vis(["Website Visitor<br/>(demo website)"])

    subgraph MP["MarketPulse Platform"]
        subgraph Auth["Authentication & Users"]
            UC1("Register / Login / Logout")
            UC2("Manage profile & password")
            UC3("Manage users & assign roles")
        end
        subgraph Accounts["Accounts"]
            UC4("CRUD companies")
            UC5("Search / filter / sort companies")
            UC6("View company timeline & score breakdown")
            UC7("Manage contacts")
        end
        subgraph Sales["Sales"]
            UC8("Assign leads to reps")
            UC9("Update lead status (7 stages)")
            UC10("Add notes & follow-ups")
            UC11("Manage tasks & due dates")
        end
        subgraph Marketing["Marketing"]
            UC12("Create / edit / archive campaigns")
            UC13("Define target audience criteria")
            UC14("Select target companies")
            UC15("View campaign performance")
        end
        subgraph Intel["Intelligence (system-driven)"]
            UC16("Browse pages / download brochure / submit enquiry")
            UC17("Record website activities")
            UC18("Calculate intent score & classify")
            UC19("Analytics dashboard")
            UC20("Receive real-time notifications")
        end
    end

    admin --> UC1 & UC2 & UC3 & UC4 & UC5 & UC6 & UC7 & UC19 & UC20
    sm --> UC1 & UC2 & UC4 & UC5 & UC8 & UC11 & UC19 & UC20
    sr --> UC1 & UC2 & UC6 & UC9 & UC10 & UC11 & UC20
    mm --> UC1 & UC2 & UC12 & UC13 & UC14 & UC15 & UC19 & UC20
    vis --> UC16
    UC16 --> UC17 --> UC18
    UC18 -.->|"triggers"| UC20
```

## Notes

- **Admin** inherits every read capability (all companies, leads, campaigns, application-wide analytics).
- **Sales Representative** sees only assigned companies and leads; this scoping is enforced in the backend services, not just hidden in the UI.
- The visitor is the only actor that never authenticates; activity ingestion is the single public endpoint and is dedup-guarded.

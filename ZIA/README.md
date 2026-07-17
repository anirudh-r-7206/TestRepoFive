## Application Overview
This Zoho Creator app captures hotel review submissions with the hotel name, submitted email ID, review text, and a Zia sentiment analysis result. A web dashboard, review report, and built-in user administration module are included.

## Forms
| Form Name | Purpose | Key Lookups |
|---|---|---|
| Hotel_Reviews | Captures hotel review submissions and review sentiment. | None |
| Add_Users | Mandatory built-in user administration form for adding/updating app users. | None |

## Reports
| Report Name | Type | Source Form |
|---|---|---|
| All_Hotel_Reviews | Default list | Hotel_Reviews |
| All_Users | Default list | Add_Users |

## Pages
| Page Name | Purpose | Key Components |
|---|---|---|
| Review_Dashboard | Provides review totals and recent submission overview. | HTML snippet with KPI cards and recent review table |

## Design Decisions
- Used Creator default profiles; no custom profile files or roles were generated.
- Used declarative mandatory validation for core submission fields.
- Configured Zia sentiment analysis on Review for automated review classification.
- Included the mandatory Add_Users module verbatim for in-app user administration.
- Surfaced the app on web with menu sections for dashboard, reviews, users, and shared analytics.

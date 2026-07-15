## Application Overview
Registrations is a simple Zoho Creator app for capturing subject registrations and tracking their review status. Each record stores a registrant name, one selected subject, and a status that defaults to Submitted.

## Forms
| Form Name | Purpose | Key Lookups |
|---|---|---|
| Registration | Captures registration name, subject choice, and status | None |
| Add_Users | Admin user management for app access | None |

## Reports
| Report Name | Type | Source Form |
|---|---|---|
| All_Registrations | Default list | Registration |
| All_Users | Default list | Add_Users |

## Pages
| Page Name | Purpose | Key Components |
|---|---|---|
| None | No custom dashboards were requested | N/A |

## Design Decisions
- Subject uses radio buttons so only one option can be selected.
- Status uses a picklist with declarative default value Submitted; no workflow is needed.
- The mandatory Add_Users module is included for in-app user administration.
- Web menu and report layouts are configured for all reports.

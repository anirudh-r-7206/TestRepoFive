## Application Overview
This Zoho Creator app manages simple registration records. Users can enter a name, choose one subject, and track each registration with a status that defaults to Submitted.

## Forms
| Form Name | Purpose | Key Lookups |
|---|---|---|
| Registration | Captures the registrant name, selected subject, and approval status. | None |
| Add Users | Standard admin form for adding, updating, and deleting app users. | None |

## Reports
| Report Name | Type | Source Form |
|---|---|---|
| All Registrations | List | Registration |
| Registration By Status | Kanban | Registration |
| All Users | List | Add Users |

## Pages
| Page Name | Purpose | Key Components |
|---|---|---|
| None | No custom dashboards were required for this simple registration app. | N/A |

## Design Decisions
- Status uses a declarative default value of `Submitted`, avoiding an unnecessary workflow.
- Subject is a single-select choice field with only maths, english, and science.
- Web quick/detail layouts were added for every report.
- The mandatory Users module is included for administrator-managed access.
- Users menu icons were adjusted to valid icons recognized by the app compiler.
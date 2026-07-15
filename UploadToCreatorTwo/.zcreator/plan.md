This app will capture simple subject registrations and track each record through a Submitted, Approved, or Rejected status. It will include a default registration list/report, basic web navigation, and the mandatory in-app user management module for administrators.

## User Profiles

Use the platform’s built-in profiles for access; no custom profile shells are needed for this simple app.

No custom profiles are required. Rely on the system-created default profiles (Administrator, Developer, Read, Write, Customer as applicable). Do not create profile .ds files in this segment. Permissions for default profiles will be handled in the Permissions segment.

**Implementation notes:** Do not write any profile files in this segment because default Creator profiles are sufficient and custom profiles were not requested.

## Registration

This form stores each registration request with the registrant’s name, selected subject, and current approval status. New records start as submitted and can later be reviewed through reports.

Create one stateful form `Registration` under `Components/Registration/Forms/Registration.ds`.

Form details:
- Form link name: `Registration`; display name: `Registration`; success message: `Registration submitted successfully`.
- Fields in order:
  1. `Section` with type `section`, row `1`, column `0`, width `medium`.
  2. `Name` with type `text`, display name `Name`, mandatory (`must have`), maxchar `255`, row `1`, column `1`, width `medium`.
  3. `Subject` with type `picklist`, display name `Subject`, mandatory (`must have`), values exactly `{ "maths", "english", "science" }`, row `1`, column `1`, width `medium`.
  4. `Status` with type `picklist`, display name `Status`, values exactly `{ "Submitted", "Approved", "Rejected" }`, initial value exactly `"Submitted"`, row `1`, column `1`, width `medium`.
- Actions: on add Submit and Reset; on edit Update and Cancel.

Reports under `Components/Registration/Reports/`:
- `All_Registrations.ds`: default list report `All_Registrations`, display name `All Registrations`, source form `Registration`, columns `Name`, `Subject`, `Status`, filters `Subject` and `Status`, group by `Status ascending`, sort by `Name ascending`.
- `Registration_By_Status.ds`: kanban report `Registration_By_Status`, display name `Registration By Status`, source form `Registration`, columns `Name`, `Subject`, `Status`, filters `Subject` and `Status`, sort by `Name ascending`, options display field `Status`, sort order `custom`, record count enabled. If custom sort order syntax is unclear, use ascending sort order instead.

No workflows are needed because the status default is static and should be implemented declaratively with `initial value = "Submitted"`. Do not include permissions, device layouts, or menu mappings in this segment.

**Implementation notes:** Use declarative `initial value = "Submitted"` for Status instead of a workflow. Subject must be single-select; use picklist or radiobuttons with exactly maths, english, science. Include a first Section field per form rules.

## Users Module

Adds the standard in-app user administration screen so administrators can invite, update, or remove app users without leaving the application.

Read `users_module` documentation and emit the exact mandatory files under `Components/Add_Users/`:
- `Components/Add_Users/Forms/Add_Users.ds`
- `Components/Add_Users/Reports/All_Users.ds`
- `Components/Add_Users/Reports/DeviceUI/web_All_Users.ds`
- `Components/Add_Users/FormWorkflows/Delete_Users.ds`
- `Components/Add_Users/FormWorkflows/Add_Update_User.ds`
- `Components/Add_Users/FormWorkflows/Disable_email.ds`
- `Components/Add_Users/FormWorkflows/Populate_profiles_on_load.ds`
Do not redesign fields, reports, or workflow logic. The form/report/workflow contents are fixed by the documentation. Permissions and web menu/form mapping are handled in the Permissions and UI Configuration segments.

**Implementation notes:** Emit the mandatory Users module files verbatim from the users_module documentation. UI/menu mappings and permissions are handled in later segments.

## Permissions

Configure access so regular users can submit and view registrations while administrators can also manage app users.

Create permission/profile DS files under `Permissions/Profiles/` as needed for the default profiles used by the app. Use complete ModulePermissions for all forms and reports that exist: `Registration`, `Add_Users`, reports `All_Registrations`, `Registration_By_Status`, and `All_Users`.

Administrator permissions:
- `Registration`: enabled Create, Edit, Delete, View, Tab; all fields visible; report permissions for `All_Registrations` and `Registration_By_Status` include View, Edit, Delete as supported by profile syntax.
- `Add_Users`: enabled Create, Edit, Delete, View, Tab; all fields visible; report permission for `All_Users` includes View, Edit, Delete as supported.

Write/general user permissions:
- `Registration`: enabled Create, Edit, View, Tab; all fields visible; report permissions for `All_Registrations` and `Registration_By_Status` include View and Edit as supported.
- Omit `Add_Users` entirely so non-admin users cannot manage users.

Read-only user permissions, if a default Read profile file is emitted:
- `Registration`: enabled View and Tab; all fields visible; report permissions for `All_Registrations` and `Registration_By_Status` include View only.
- Omit `Add_Users`.

Do not add roles; no role hierarchy is required.

**Implementation notes:** Read existing form/report files before writing. Since no custom profile shells exist, create/modify default profile permission blocks only if DS supports default profile files; otherwise implement the closest supported share_settings profile permissions for Administrator and general write/read profiles.

## UI Configuration

Add web form label placement, navigation menu entries, and report quick/detail layouts so the application is easy to use from the web interface.

Create web UI configuration files and device report layouts.

Files:
1. `UI/web/forms.ds`:
- Include `form Registration { label placement = left }`.
- Include `form Add_Users { label placement = left }`.

2. `UI/web/menu.ds`:
- Create a web menu with a main section for registrations and the mandatory Users section before `SharedAnalytics_Section`.
- Registration section display name `Registrations`, use an education or files icon from the icon docs, include:
  - form `Registration`
  - report `All_Registrations`
  - report `Registration_By_Status`
- Users section exactly as required by the Users Module docs:
  - display name `Users`, icon `users-2-woman`, form `Add_Users` with icon `users-2-b-add`, report `All_Users` with icon `tech-desktop`.
- Include `SharedAnalytics_Section` with `type = shared_user_report_section`.

3. `UI/web/customize.ds`:
- Add a basic web customize block using default/simple font and color preferences per device customization docs.

4. `Components/Registration/Reports/DeviceUI/web_All_Registrations.ds`:
- Report block `All_Registrations` with quickview and detailview layouts.
- Fields in both quickview and detailview: `Name`, `Subject`, `Status`.
- Include standard Edit/Delete/View Record menu/action entries where valid.

5. `Components/Registration/Reports/DeviceUI/web_Registration_By_Status.ds`:
- Report block `Registration_By_Status` with quickview and detailview layouts.
- Fields in both quickview and detailview: `Name`, `Subject`, `Status`.
- Include standard Edit/Delete/View Record menu/action entries where valid.

No phone/tablet layouts are required unless the docs require defaults.

**Implementation notes:** Mandatory: emit web device layout for every report, including Registration reports. The Add_Users web device layout is already emitted by the Users Module; do not rewrite it unless required. Include SharedAnalytics_Section in the menu.
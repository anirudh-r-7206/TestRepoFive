A simple Registrations app for capturing a person's name, chosen subject, and approval status. New records start as Submitted and can later be updated to Approved or Rejected.

## User Profiles

The app will use Creator’s standard built-in profiles and will not add any custom access groups unless you later request them.

User Profiles segment:
- Do not write any custom profile files.
- Use default Creator/system profiles only.
- No roles are required because the app does not need a role hierarchy or record-visibility hierarchy.
- Permissions for the Registration and mandatory Add_Users module will be handled in the Permissions segment after the forms and reports exist.

**Implementation notes:** No shell profile files are required because no custom profiles are defined. Default Creator profiles such as Administrator are system-provided.

## Registration

This form captures each registration with the registrant’s name, one selected subject, and a status that starts as Submitted.

Business form segment for form link name Registration:
- Form: Registration, display name "Registration".
- Fields:
  - Mandatory first section field named Section, type section, row 1, column 0, width medium. Use the simple fixed section pattern compatible with Creator imports.
  - Name: type text, display name "Name", mandatory, single-line, maxchar 255, row 1, column 1, width medium.
  - Subject: type radiobuttons, display name "Subject", mandatory, static values {"maths", "english", "science"}, layout 1, row 1, column 1, width medium. This enforces only one selected subject.
  - Status: type picklist, display name "Status", mandatory, static values {"Submitted", "Approved", "Rejected"}, initial value "Submitted", row 1, column 1, width medium.
- Form actions:
  - on add: submit button display "Submit" and reset button display "Reset".
  - on edit: submit button display "Update" and cancel button display "Cancel".
- Reports:
  - default list report All_Registrations, display name "All Registrations", source form Registration, columns Name, Subject, Status, filters Subject and Status, sort by Name ascending.
- Workflows: none. The Submitted default must be handled declaratively on Status with initial value "Submitted".
- Blueprints: none.
- Do not include permissions, device mappings, or UI configuration in this segment.

**Implementation notes:** Use declarative choice/default properties, not workflows. Avoid dynamic field behavior. Ensure section syntax imports cleanly in Creator: first field must be a section and fields must sit in the same row under that section.

## Users Module

The app will include the standard Users module so an administrator can add, update, and remove app users from inside the app.

Mandatory Users Module segment:
- ReadDoc users_module and write the exact fixed bundle under Components/Add_Users/.
- Files to write exactly as documented:
  - Components/Add_Users/Forms/Add_Users.ds
  - Components/Add_Users/Reports/All_Users.ds
  - Components/Add_Users/Reports/DeviceUI/web_All_Users.ds
  - Components/Add_Users/FormWorkflows/Delete_Users.ds
  - Components/Add_Users/FormWorkflows/Add_Update_User.ds
  - Components/Add_Users/FormWorkflows/Disable_email.ds
  - Components/Add_Users/FormWorkflows/Populate_profiles_on_load.ds
- Do not redesign fields, reports, or workflow logic.
- Keep form link name Add_Users unless there is an existing business form conflict; none is planned.
- Permissions for Add_Users and All_Users are handled in the Permissions segment.
- UI/web/forms.ds and UI/web/menu.ds entries are handled in UI Configuration.

**Implementation notes:** Emit the mandatory Users module exactly as documented under Components/Add_Users/. UI/web and Permissions entries are handled in later converge segments.

## Permissions

Access will be configured so normal app users can use the registration records while only administrators can manage users.

Permissions segment:
- Read the existing form/report files for Registration and Add_Users to verify the fields and reports.
- Create or update profile permission DS files as supported by the permissions docs.
- Administrator-style access:
  - Registration: Create, View, Edit, Delete, Tab as appropriate; all fields visible; All_Registrations report View.
  - Add_Users: Create and Tab; all fields visible; All_Users report View. Only admin-style profiles get this module.
- Standard non-admin access, if explicit default profile files are needed:
  - Registration: Create, View, Edit, Tab as appropriate; all fields visible; All_Registrations report View.
  - Omit Add_Users from non-admin ModulePermissions.
- No roles or sharing hierarchy.

**Implementation notes:** If using default Administrator profile requires a profile block, include Administrator permissions; otherwise use the documented default/system profile approach supported by the DS docs.

## UI Configuration

The web interface will expose the registration form, registrations report, and Users section in the navigation menu with appropriate layouts.

UI Configuration segment:
- UI/web/forms.ds:
  - form Registration { label placement = left }
  - form Add_Users { label placement = left }
- Components/Registration/Reports/DeviceUI/web_All_Registrations.ds:
  - report All_Registrations quickview and detailview layouts.
  - quickview fields must include Name, Subject, Status.
  - detailview fields must include Name, Subject, Status.
  - Include standard Edit/Delete/View Record menu/action entries consistent with device report examples.
- Do not rewrite Components/Add_Users/Reports/DeviceUI/web_All_Users.ds because it belongs to the Users Module segment and is fixed by docs.
- UI/web/menu.ds:
  - Include a main section for Registrations with form Registration and report All_Registrations.
  - Include the mandatory Users section with form Add_Users and report All_Users before SharedAnalytics_Section.
  - Include SharedAnalytics_Section as required by device docs.
  - Use valid icons from icons docs.
- UI/web/customize.ds:
  - Emit standard web customization preferences if required by docs/project convention.
- Tablet/phone configs are not required unless the app is later requested for those devices.

**Implementation notes:** Mandatory: emit web DeviceUI for every report, including All_Registrations. Include SharedAnalytics_Section in web menu. Add form mappings for Registration and Add_Users.
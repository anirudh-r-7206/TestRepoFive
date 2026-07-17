This app captures hotel review submissions with the hotel name, the submitter’s email address, review text, and a Zia keyword-extraction result based on the email field as requested. It uses Creator’s default profiles and includes the mandatory built-in users module for app-user administration.

## User Profiles

The app will use Zoho Creator’s built-in default profiles rather than custom access profiles. No custom profile shell files are needed for this setup.

No custom profile files will be written because the user selected Creator’s default profiles. Rely on the automatically created Read, Write, Developer, Administrator, and Customer profiles. Do not create Permissions/Profiles/*.ds files in this segment. Do not create roles.

**Implementation notes:** This is intentionally a no-op implementation segment; keep it first so later segments know default profiles are in use.

## Hotel_Reviews

This form stores each hotel review submission, including the hotel identity, the submitter contact, the detailed review, and the AI-generated keywords.

Create one stateful form and one default list report under Components/Hotel_Reviews/.

Form file: Components/Hotel_Reviews/Forms/Hotel_Reviews.ds
Form link name: Hotel_Reviews
Display name: Hotel Reviews
Form properties: success message = "Thank you for submitting your hotel review."
Fields, in order:
1. Review_Details: type = section, displayname = "Review Details", row = 1, column = 0, width = medium.
2. Hotel_Name: must have, type = text, displayname = "Hotel Name", maxchar = 255, row = 1, column = 1, width = medium.
3. Email_ID: must have, type = email, displayname = "Submitted Email ID", maxchar = 80, row = 1, column = 1, width = medium, personal data = true.
4. Review: must have, type = textarea, displayname = "Review", height = 150px, row = 1, column = 1, width = medium.
5. Email_Keywords: type = text, displayname = "Email Keywords", row = 1, column = 1, width = medium, AI_Properties block with fieldtype = keyword_extraction and basefield = Email_ID. This Zia keyword extraction field must be based on Email_ID exactly as the user requested, not Review.
Actions: on add submit button displayname "Submit" and reset button displayname "Reset"; on edit update button displayname "Update" and cancel button displayname "Cancel".

Report file: Components/Hotel_Reviews/Reports/All_Hotel_Reviews.ds
Report link name: All_Hotel_Reviews
Type: default list
Display name: All Hotel Reviews
show all rows from Hotel_Reviews with columns: Hotel_Name as "Hotel Name", Email_ID as "Submitted Email ID", Review with foldcontent = enable, Email_Keywords as "Email Keywords".
Filters: Hotel_Name and Email_ID.
Sort by: Hotel_Name ascending.

No workflows, blueprints, report workflows, payment workflows, batch workflows, or scheduled workflows are required for this business form.

**Implementation notes:** Use declarative field modifiers for mandatory fields. Use AI_Properties on the text field for Zia keyword extraction. Do not add permissions or UI device files in this segment.

## Review_Dashboard

A simple dashboard will provide an at-a-glance overview of captured reviews and recent submissions.

Create one dashboard page under Pages/.

Page file: Pages/Review_Dashboard.ds
Page link name: Review_Dashboard
Display name: Review Dashboard
Use a .dshtml snippet rather than native panels/charts for the dashboard UI.

Snippet file: Pages/Review_Dashboard/Review_Dashboard_Summary.dshtml
The snippet should render a compact dashboard with: total review count, unique hotel count, keyword coverage count, and a recent review table showing the latest records with hotel name, submitted email ID, review excerpt, and extracted keywords. Include inline Deluge in the snippet to query Hotel_Reviews records, compute counts, and render recent records. Use Nucleo icon classes where icons are needed; do not use emojis.

Main page content: include a single <dsp> HTML snippet wrapper referencing Review_Dashboard_Summary.dshtml using the documented <file name:.../> CDATA pattern. No typed page parameters are needed. No page onload script is needed because the snippet can compute its values inline.

The page must be mapped in the UI Configuration segment, not here.

**Implementation notes:** Use page-builder for this segment. Prefer the documented XML-style page file with <page>, <content>, and snippet file reference.

## Users Module

The standard app-user administration module will be included so administrators can add, update, or remove users from inside the app.

Emit the mandatory built-in Users module exactly as specified by resources/docs/users_module.md under Components/Add_Users/.

Files to create verbatim:
1. Components/Add_Users/Forms/Add_Users.ds
2. Components/Add_Users/Reports/All_Users.ds
3. Components/Add_Users/Reports/DeviceUI/web_All_Users.ds
4. Components/Add_Users/FormWorkflows/Delete_Users.ds
5. Components/Add_Users/FormWorkflows/Add_Update_User.ds
6. Components/Add_Users/FormWorkflows/Disable_email.ds
7. Components/Add_Users/FormWorkflows/Populate_profiles_on_load.ds

Do not redesign the form fields, report, or workflow logic. Do not add menu or UI/web/forms mappings here; those belong in the UI Configuration segment. Do not add permissions here; permissions are handled in the Permissions segment. No naming conflict is expected because the business form is Hotel_Reviews.

**Implementation notes:** Read users_module immediately before writing. The module contents are fixed.

## Permissions

The app will rely on Creator’s default profiles, so no custom profile permission files need to be emitted.

No Permissions/Profiles/*.ds files should be created because the user selected default profiles and the platform automatically creates Read, Write, Developer, Administrator, and Customer profiles when no custom profiles exist. Do not create default profile files unless explicitly requested by the user. Do not create roles. Document that Add_Users access is governed by Creator default profile behavior rather than custom ModulePermissions in this app.

**Implementation notes:** This is intentionally a no-op implementation segment due to the default-profile decision.

## UI Configuration

The web interface will include form label placement, navigation, styling, and report layouts so the review form, report, dashboard, shared analytics, and users module are accessible from the menu.

Create web UI configuration and device report layouts.

File: UI/web/forms.ds
Create forms block with:
- form Hotel_Reviews { label placement = left }
- form Add_Users { label placement = left }

File: Components/Hotel_Reviews/Reports/DeviceUI/web_All_Hotel_Reviews.ds
Create report All_Hotel_Reviews with quickview and detailview layouts. Both quickview and detailview fields must match fields present in Components/Hotel_Reviews/Reports/All_Hotel_Reviews.ds: Hotel_Name as "Hotel Name", Email_ID as "Submitted Email ID", Review, Email_Keywords as "Email Keywords". Include Edit, Duplicate, Delete menu actions and View Record click/right-click actions for web.

Do not recreate Components/Add_Users/Reports/DeviceUI/web_All_Users.ds in this segment because it is created by the mandatory Users Module segment.

File: UI/web/menu.ds
Create menu block with one space Review_Management. Include sections in this order:
1. Dashboard_Section: displayname "Dashboard", icon business-chart-bar-33, page Review_Dashboard with icon business-chart-pie-36.
2. Reviews_Section: displayname "Hotel Reviews", icon food-plate, form Hotel_Reviews icon food-store, report All_Hotel_Reviews icon business-notes.
3. Users: displayname "Users", icon users-multiple-11, form Add_Users icon users-add-27, report All_Users icon tech-desktop.
4. SharedAnalytics_Section exactly with type = shared_user_report_section, displayname = "Reports", icon = "business-chart-bar-33".
Add preference icon block with style = outline and show = {space,section,component}.

File: UI/web/customize.ds
Create customize block with font = "lato", color options color = "11", logo preference = "app_icon" and placement = "left". Omit layout if using default theme/variant.

No phone/tablet files are required because only web is being surfaced in this plan.

**Implementation notes:** Verify all device report fields exist in the parent report columns. Include SharedAnalytics_Section exactly once.
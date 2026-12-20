# Records and collaboration

## Imports, exports, translations, and spreadsheets

### List export defaults
Version boundary: Changed in 19.0

The export wizard displays only visible fields by default. Its default field selection and order match the underlying list view.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Translation Mode module
Version boundary: Added in 20.0

Install **Translation Mode** to open an in-context module translation interface via the command palette. The interface uses Weblate.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Multilingual field imports and exports
Version boundary: Added in 20.0

Import translations for text fields from Excel or CSV. Exports can include translatable fields per language with the ISO language code.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Spreadsheet spill range references
Version boundary: Added in 20.0

Use the `#` operator after a cell reference to address its entire spilled range. For example, if A1 contains `=SEQUENCE(3)`, `=SUM(A1#)` sums its spill.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Records, activities, and chatter

### Activity lifecycle
Version boundary: Changed in 19.0

Marking an activity as done keeps the activity. My Activities also lets users create standalone activities without a linked record.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Property history on parent changes
Version boundary: Added in 19.0

Changing a record's parent logs its property values in the chatter.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Chatter tracking values
Version boundary: Removed in 20.0

Odoo generates tracking messages on the fly and uses the new framework for features such as burndown charts and stage durations. Administrators who still need tracking values can install a dedicated module.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Offline record changes
Version boundary: Added in 20.0

Users can create, edit, archive, unarchive, and delete records while offline. They can also rerun searches they previously executed.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Contacts and customer communication

### Customer recipients and followers
Version boundary: Changed in 19.0

Sending a message to customers leaves their follower status unchanged. Previous message recipients are suggested for future messages.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Product and contact blocking messages
Version boundary: Removed in 19.0

Product and contact messages support warnings only. These warnings appear at the top of the screen and allow users to continue.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Contact Mobile field
Version boundary: Removed in 19.0

Odoo removed the **Mobile** field from the Contacts model and logged its value in the chatter.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Live Chat access
Version boundary: Changed in 19.0

Live Chat users can view conversations from other agents. Only Live Chat administrators can configure channels and chatbots.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Membership app
Version boundary: Removed in 19.0

The Partnership module replaces Membership and lets users assign grades and pricelists to members or partners.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Multiple partner identifiers
Version boundary: Added in 20.0

Use the multi-ID feature on a contact form to enter several identifiers, such as a DUNS number and a national identifier. Odoo validates identifiers by type. The Türkiye localization uses this feature for identifiers such as MERSIS numbers, which previously used tags.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Project, Field Service, and Maintenance

### Field Service in Planning
Version boundary: Changed in 20.0

The standalone Field Service app was discontinued and its features moved to Planning.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Field Service worksheets
Version boundary: Changed in 20.0

Property fields replace Studio fields in Field Service worksheet templates. Worksheets can be added to shift templates.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Project portal access
Version boundary: Changed in 20.0

Customers can be given portal access as project collaborators without becoming followers. Tasks can be assigned to portal users who follow the project.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Maintenance email alias
Version boundary: Changed in 19.0

The email alias field moved from the equipment category to the maintenance team.

Source: <https://www.odoo.com/odoo-19-release-notes>

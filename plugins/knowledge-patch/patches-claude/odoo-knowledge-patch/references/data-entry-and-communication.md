# Data entry and communication

## Record entry and export

### List export defaults
Version boundary: Changed in 19.0

The export wizard displays only visible fields by default. Its default field selection and order match the underlying list view.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Offline record changes
Version boundary: Added in 20.0

Users can create, edit, archive, unarchive, and delete records while offline. They can also rerun searches they previously executed.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Decimal input
Version boundary: Changed in 20.0

Users can type either a period or a comma as the decimal separator regardless of their profile localization.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Relative edits on duration fields
Version boundary: Added in 20.0

Duration fields accept `+=`, `-=`, `*=`, and `/=`. For example, entering `+=2` on a duration of 10 hours sets it to 12 hours.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Multiple partner identifiers
Version boundary: Added in 20.0

Use the multi-ID feature on a contact form to enter several identifiers, such as a DUNS number and a national identifier. Odoo validates identifiers by type. The Türkiye localization uses this feature for identifiers such as MERSIS numbers, which previously used tags.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Module translation

### Translation Mode module
Version boundary: Added in 20.0

Install **Translation Mode** to open an in-context module translation interface via the command palette. The interface uses Weblate.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Properties and messages

### Property values in email templates
Version boundary: Added in 19.0

Email templates can use property field values.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Property history on parent changes
Version boundary: Added in 19.0

Changing a record's parent logs its property values in the chatter.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Customer recipients and followers
Version boundary: Changed in 19.0

Sending a message to customers leaves their follower status unchanged. Previous message recipients are suggested for future messages.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Dynamic mailing lists
Version boundary: Added in 20.0

Odoo calculates a dynamic mailing list's recipients when it processes the mailing.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Spreadsheet formulas

### Spreadsheet spill range references
Version boundary: Added in 20.0

Use the `#` operator after a cell reference to address its entire spilled range. For example, if A1 contains `=SEQUENCE(3)`, `=SUM(A1#)` sums its spill.

Source: <https://www.odoo.com/odoo-20-release-notes>

# Access control and permissions

## Record access

### Access right records
Version boundary: unversioned, documented as of 2026-12-20

Define access entries on `ir.access`. Set `operation` to a subsequence of `crud` (create, read, update, delete), such as `r` for read or `cd` for create and delete.

```xml
<odoo>
    <record id="access_company_internal_read" model="ir.access">
        <field name="name">Read allowed companies</field>
        <field name="model_id" ref="base.model_res_company"/>
        <field name="group_id" ref="base.group_user"/>
        <field name="operation">r</field>
        <field name="domain">[('id', 'in', company_ids)]</field>
    </record>
</odoo>
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/security.html>

### Global restrictions and group grants
Version boundary: unversioned, documented as of 2026-12-20

An empty `group_id` makes an access entry a restriction for every user. For the given model and operation, a record must satisfy every global restriction and at least one grant from a group the user belongs to directly or through `implied_ids`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/security.html>

### Access right domain evaluation
Version boundary: unversioned, documented as of 2026-12-20

An unset `domain` behaves like `[]` and matches every record of the model. The Python expression can use `time` (the Python module), `user` (a singleton recordset), `company_id` (the selected company's ID), and `company_ids` (a list of IDs of all companies the user can access).

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/security.html>

### Accessible records in x2many fields
Version boundary: Changed in Odoo Online 19.3

Reading a `One2many` or `Many2many` field returns only the related records accessible to the caller.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Comodel permissions in domains
Version boundary: Added in Odoo Online 19.3

A domain can use the `access` operator to check permissions on a relational field's comodel explicitly.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

## Group privileges and app permissions

### Group privileges on the user form
Version boundary: unversioned, documented as of 2026-12-20

`res.groups.privilege_id` associates groups with an app and presents them as an exclusive selection on the user form.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/security.html>

### Product management permissions
Version boundary: Changed in 19.0

Product management access rights are separate from other groups by default.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Attendance Officer access
Version boundary: Added in 19.0

The Attendance Officer level grants access to attendance records and reports for all employees and excludes settings and configuration.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Live Chat access
Version boundary: Changed in 19.0

Live Chat users can view conversations from other agents. Only Live Chat administrators can configure channels and chatbots.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Point of Sale employee access
Version boundary: Changed in 20.0

Employee access levels were renamed, and a restrictive **Supervised** access level was added.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Project portal access
Version boundary: Changed in 20.0

Customers can be given portal access as project collaborators without becoming followers. Tasks can be assigned to portal users who follow the project.

Source: <https://www.odoo.com/odoo-20-release-notes>

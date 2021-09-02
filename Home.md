# Intro
The ansibleforms webapplication is a very lightweight frontend GUI to launch ansible playbooks or awx templates.  The form fields result in extravars.
The application use environment variables and a single forms.json file, which describes the forms.

# Forms.json
The forms.json file is validated against a json scheme and needs to be very precise.  This documentation breaks down the format piece by piece.
The json format contains out of 3 major parts
```javascript
{
    "categories": [...],  // a list of category objects
    "roles": [...],       // a list of role objects
    "forms": [...]        // a list of form objects
}
```
## Category object
A category contains a **name** and **icon** property.  The idea is to visually group forms together.
The icon is based on fontawesome [https://fontawesome.com](https://fontawesome.com).
**_The "Default" category is mandatory and is automatically used for forms missing the categories property_**.
```javascript
    /* example categories */
    {
        "name": "Default",      // the Default role is mandatory
        "icon": "fa-bars"
    },
    {
        "name": "Provisioning",
        "icon": "fa-pencil"
    },
    {
        "name": "Decommissioning",
        "icon": "fa-trash-alt"
    }
```
## Role object
A role has a name and a list of groups.  The idea is to create Role Base ACcess (RBAC).  The groups can either be local or ldap, and thus start with local/ or ldap/.  The role "public" with an empty "groups" array is mandatory to allow public access.
```javascript
    /* example roles */
    {
        "name": "admin",
        "groups": [
            "local/admins",
            "ldap/Domain Admins"
        ]
    },
    {
        "name": "operator",
        "groups": [
            "local/operators"
        ]
    },
    {
        "name": "public",          // the public role is mandatory
        "groups": []
    }
```
## Form object
A form object describes a form.
### Ansible form
```javascript
    /* a form example for ansible
    {
        "name":         "Create a vm",
        "roles":        ["vmware"],                       // reference to roles defined earlier
        "description":  "Create a new virtual machine",
        "tileClass":    "has-background-success-light",   // a bulma background color style (https://bulma.io)
        "categories":   ["demo","provisioning"],          // reference to categories defined earlier
        "type":         "ansible",                        // type is awx or ansible
        "playbook":     "playbook_vm.yml",                // playbook to launch (only if type = ansible)
        "inventory":    "inventory.yml",                  // optional ansible inventory file
        "tags":         "vm,create",                      // optional ansible tags (comma separated)
        "fields":       [...]                             // list of field objects
    }
```
### AWX form
```javascript
    /* a form example for awx
    {
        "name":        "Delete a vm",
        "roles":       ["vmware"],                       // reference to roles defined earlier
        "description": "Delete a new virtual machine",
        "tileClass":   "has-background-danger",          // a bulma background color style (https://bulma.io)
        "categories":  ["demo","decommissioning"],       // reference to categories defined earlier
        "type":        "awx",                            // type is awx or ansible
        "template":    "template_vm",                    // template to launch (only if type = awx)
        "inventory":   "inventory.yml",                  // optional ansible inventory file
        "tags":        "vm,delete",                      // optional ansible tags (comma separated)
        "fields":      [...]                             // list of field objects
    }
```
## Field object
A field object describes a field in a form.  Depending on the field element and type, several properties are required or optional.
Currently the following fields are supported :
* **Text**       : a text field
* **Number**     : a numeric field
* **Password**   : a password field
* **Checkbox**   : a checkbox field (true/false)
* **Radio**      : a list of radiobutton options
* **Enum**       : a dropdown box of predefined values
* **Query**      : a dropdown box based on a SQL query
* **Expression** : a javascript expression
### Text field



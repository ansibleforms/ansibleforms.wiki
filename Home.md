# Intro
The ansibleforms webapplication is a very lightweight frontend GUI to launch ansible playbooks or awx templates.  The form fields result in extravars.
The application use environment variables and a single forms.json file, which describes the forms.

# Forms.json
The forms.json file is validated against a json scheme and needs to be very precise.  This documentation breaks down the format piece by piece.
The json format contains out of 3 major parts
```javascript
{
    "categories": [...],
    "roles": [...],
    "forms": [...]
}
```
## Categories
Categories is a list of category objects, each containing a **name** and **icon** property.  The idea is to visually group forms together.
The icon is based on fontawesome [https://fontawesome.com](https://fontawesome.com).
The "Default" category is mandatory and is automatically used for forms missing the categories property.
```javascript
"categories": [
    {
        "name": "Default",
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
]
```
## Roles
Roles is a list, each containing a role name and a list of groups.  The idea is to create Role Base ACcess (RBAC).  The groups can either be local or ldap, and thus start with local/ or ldap/.  The role "public" with an empty "groups" array is mandatory to allow public access.
```javascript
"roles": [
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
        "name": "public",
        "groups": []
    }
],
```
## Forms
The forms part is a list of form objects.
```javascript
"forms": [...]
```
### Form object
A form object can have following properties :
* **name** : a name
* **description** : a friendly description.  Keep it short though, it's not meant as help file
* **roles** : a list of roles, defined the roles section, to define who has access
* **categories** : (optional) a list of categories, defined in the categories section, to define how to group the forms.  Note that a form can be part of multiple categories, so you can group them from several angles if needed
* **tileClass** : (optional) the forms are visualized as "tiles" which you can give a bulma background color. [https://bulma.io](https://bulma.io/documentation/helpers/color-helpers/).  Bulma is a css framework that is used to visualize the web application
* **type** : **awx** or **ansible** : you can choose to run a playbook with vanilla ansible, or you can choose to invoke an awx template
* **playbook** : (only if type = ansible), the playbook yaml file
* **template** : (only if type = awx), the awx template name
* **inventory** : (optional), defines an optional inventory file to pass to ansible or awx
* **tags** : (optional), defines a comma separated list of tags to pass to ansible or awx
* **fields** : a list of field objects
```javascript
"forms": [
    {
        "name": "Create a vm",
        "roles": ["vmware"],                            // reference to roles defined earlier
        "description": "Create a new virtual machine",
        "tileClass": "has-background-success-light",    // a bulma background color style
        "categories": ["demo","provisioning"],          // reference to categories defined earlier
        "type": "ansible",                              // awx or ansible
        "playbook": "playbook_vm_create.yml",           // playbook to launch (if type = ansible)
        "template": "vm_create",                        // template to launch (if type = awx)
        "inventory": "inventory.yml",                   // optional ansible inventory file
        "tags": "vm,create",                            // optional ansible tags (comma separated)
        "fields": [...]                                 // list of field objects
    }
]
```
### Field object
A field object can have following properties :
* **element**: input, select, expression
* **type**: depending on the element value, the type can be different.
   * element = input -> text, password, number, radio, checkbox
   * element = select -> enum, query
   * element = expression -> no type property
* **name**: name of the field
* **label**: the label of the field (friendly name)
* **placeholder** : the placeholder, an optional short inline help message
* **help** : a help message below the field


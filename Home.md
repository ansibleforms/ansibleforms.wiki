Welcome to the ansibleforms wiki!

# Forms.json
The forms.json file is validated against a json scheme and needs to be very precise.  This documentation breaks down the format piece by piece.
The json format contains out of 3 major parts
```json
{
    "categories": [],
    "roles": [],
    "forms": []
}
```
## Categories
Categories is a list of objects, each containing a **name** and **icon** property.  The idea is to visually group forms together.
The icon is based on fontawesome [https://fontawesome.com](https://fontawesome.com).
The "Default" category is mandatory and is automatically used for forms missing the categories property.
```json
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
```json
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
```json
"forms": []
```
### Form object
A form object can have following properties :
* name : a name
* description : a friendly description.  Keep it short though, it's not meant as help file.
* roles : a list of roles, defined the roles section, to define who has access
* categories : (optional) a list of categories, defined in the categories section, to define how to group the forms.  Note that a form can be part of multiple categories, so you can group them from several angles if needed.
* tileClass : (optional) the forms are visualized as "tiles" which you can give a bulma background color. [https://bulma.io](https://bulma.io/documentation/helpers/color-helpers/).  Bulma is a css framework that is used to visualize the web application.
* type : **awx** or **ansible** : you can choose to run a playbook with vanilla ansible, or you can choose to invoke an awx template.
* playbook : (only if type = ansible), the playbook yaml file
* template : (only if type = awx), the awx template name
* inventory : optional 
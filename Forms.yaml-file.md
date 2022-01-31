The forms.yaml file is validated against a json scheme and needs to be very precise.  This documentation breaks down the format piece by piece.
The json format contains out of 3 major parts
```yaml
---
categories: # a list of category objects
roles:      # a list of role objects
forms:      # a list of form objects
```
## Category object
A category contains a `name` and `icon` property.  The idea is to visually group forms together.
The icon is based on FontAwesome [https://fontawesome.com](https://fontawesome.com).
**_The "Default" category is mandatory and is automatically used for forms missing the categories property_**.
```yaml
# an example
categories:
- name: Default          # is mandatory
  icon: bars
- name: Provisioning
  icon: pencil-alt
- name: Decommissioning
  icon: trash-alt
```
## Role object
A role has a name and a list of groups.  The idea is to create Role Base ACcess (RBAC).  The groups can either be local or ldap, and thus start with `local/` or `ldap/`.  The role `public` with an empty "groups" array is mandatory to allow public access.  The role `admin` with the `local/admins` is mandatory to allow admin access.
```yaml
# an example
roles:
- name: admin
  groups:
  - local/admins
  - ldap/Domain Admins
- name: operator
  groups:
  - local/operator
- name: demo
  groups:
  - local/demo
- name: public        # is mandatory
  groups: []
```
## Form object
A form object describes a form.
### Ansible form
```yaml
# an example
forms:
  - name: Create a vm
    roles:                                         # reference to roles defined earlier
    - vmware
    description: Create a virtual machine
    help: |
      This Form creates a virtual machine.  it will connect to `vcenter`.  This help is Markdown
      so you can use **markdown** markup to highlight __certain words__.
    showHelp: true                                 # show help on load
    icon: computer                                 # a font awesome icon
    categories:                                    # reference to categories defined earlier
    - Demo
    - Vmware
    tileClass: has-background-success-light        # a bulma background color style (https://bulma.io)
    playbook: playbook_vm.yml                      # playbook to launch (only if type = ansible)
    inventory: inventory.yml                       # optional ansible inventory file
    check: false                                   # run in checkmode or not
    diff: false                                    # show differences
    tags: vm,create                                # optional ansible tags (comma separated)
    type: ansible                                  # type is awx or ansible
    fields:                                        # list of field objects
```
### AWX form
```yaml
  - name: Delete a vm
    roles:                                         # reference to roles defined earlier
    - vmware
    description: Delete a virtual machine
    help: This Form deletes a virtual machine.
    showHelp: true                                 # show help on load
    image: https://picsum.photos/64                # an image url (can be base64)
    categories:                                    # reference to categories defined earlier
    - Demo
    - Vmware
    tileClass: has-background-danger               # a bulma background color style (https://bulma.io)
    template: remove_vm                            # template to launch (only if type = awx)
    inventory: inventory.yml                       # optional ansible inventory file
    check: false                                   # run in checkmode or not
    diff: false                                    # show differences
    tags: vm,delete                                # optional ansible tags (comma separated)
    type: awx                                      # type is awx or ansible
    fields:                                        # list of field objects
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
* **Query**      : a dropdown box based on SQL query or Javascript expression
* **Expression** : an SQL query or javascript expression




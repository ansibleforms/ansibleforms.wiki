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

The properties are self explanatory.

### Text field
```yaml
  - type: text
    name: username
    label: Username
    default: ansibleguy
    placeholder: type a username
    required: true
    minLength: 4
    maxLength: 10
    regex:
      expression: "^[a-zA-Z]*$"
      description: Must be alpha numeric
    icon: user
    help: A help message
```

**Responsiveness : **
By default the field triggers a changed (for cascading expressions) when focus is lost.  
However, you can add responsiveness whilst typing by adding the property `keydown: true`

**String Validations :**
* minLength
* maxLength
* regex :
  * expression : regex-string
  * description : optional error description (must match...)
* notIn :
  * field : another "array" field (query or expression)
  * description : optional error description (must not be in list ...)
* in :
  * field : another "array" field (query or expression)
  * description : optional error description (must be in list ...)

### Number field
```yaml
  - type: number
    name: numberfield
    label: Number
    default: '1'
    required: true
    minValue: 0
    maxValue: 10
    help: A help message
```
### Password field
```yaml
  - type: password
    name: mypassword
    label: Password
    default: ''
    required: true
    minLength: 8
    maxLength: 20
    regex:
       expression: "^(?=.*[a-z])(?=.*[A-Z])(?=.*[0-9])(?=.*[!@#\\$%\\^&\\*])"
       description: Must contain at least 1 numeric, 1 special, 1 upper and 1 lower character
    icon: lock
  - type: password
    name: mypassword_verify
    label: Verify Password
    default: ''
    sameAs: mypassword       # sameas-validation : value must be the same as the field 'password'
    icon: lock
```
### Enum field
The enum field is a simple predefined dropdown.  You can easily replace it with the expression-based query-field.
```yaml
  - type: enum
    name: country
    label: Country
    default: belgium
    values:
    - belgium
    - netherlands
    required: true
```
### Multi enum field
```yaml
  - type: enum
    name: languages
    label: Languages
    default: []       # multi requires array as default
    values:
    - english
    - dutch
    - french
    - spanish
    - german
    - swedish
    - chinese
    multiple: true
    size: 4
    required: true
    icon: flag
    help: You can select multiple languages if you want !
```
### Radio field
```yaml
  - type: radio
    name: linuxfavourite
    label: Choose your favorite linux flavour
    values:
    - CentOS
    - Ubuntu
    - Red Hat
    - Debian
    default: CentOS
    required: true
```
### Checkbox field
```yaml
  - type: checkbox
    name: areyousure
    label: Confirmation
    default: false
    placeholder: are you sure?
```
### Table field
A table field allows you to manually add multi object arrays.
```yaml
  - type: table
    name: member
    label: Add club members
    required: true
    tableFields:
      - name: firstname
        label: First Name
        type: text
        required: true
        default: ""
        minLength: 2
        regex: "[a-zA-Z]*"
        regexDescription: Must be normal characters
        icon: user
      - name: lastname
        label: Last Name
        type: text
        required: true
        default: ""
        minLength: 5
      - name: age
        label: How old ?
        type: number
        required: true
        default: 12
        minValue: 12
        maxValue: 80
      - type: enum
        name: food
        label: Favorite food
        default: veggies
        values:
          - pasta
          - pizza
          - fries
          - steak
          - veggies
      - name: paid
        label: membership
        placeholder: Paid yet ?
        type: checkbox
        required: true
        default: true
```
### Query field (aka dynamic enum)
The query field will create a powerfull dropdown box with multi-column and multiselect capabilities.
The query field can be used in 2 ways.
* **[database query](https://github.com/ansibleguy76/ansibleforms/wiki/Database+Queries)** : you can use the `query` and `dbConfig` property to query a mysql, mssql server, postgres or mongodb.
* **[expression](https://github.com/ansibleguy76/ansibleforms/wiki/Expressions)** : you can use the `expression` property to create data.  in this case the output of the expression can be :
    * **single item** : a single item like a string, integer, ...
    * **array of items** : an array of strings, integers, ...
    * **object** : a single 1-dimensional javascript object like {"name":"ansibleforms","description":"is awesome"}
    * **array** of objects : an array of objects like [{"name":"ansibleforms","description":"is awesome"},{"name":"ansibleguy","description":"is the best"}]  

The expression itself is pure javascript.

The expression itself is **pure javascript**.  You can do inline javascript or you can use a function.
[Read more on security concerns about expressions](https://github.com/ansibleguy76/ansibleforms/wiki/Security-Concerns#expressions)
You can extend the functions with your own in the `custom.js` file.  You can have synchronous and asynchronous functions.
This allows you to retrieve any kind of data, whether it's reading a file or accessing a rest-api, ....
You can run the expression locally in the browser for simple expressions.  This is faster and there is no limitation on the expression.

Advanced helper functions are available to query from rest for example.  
[Read more about expressions](https://github.com/ansibleguy76/ansibleforms/wiki/Expressions)

*Extra Options:*
* **multiple** : allow multiple/output array format
* **default** : see more info in the section "Default values"
* **outputObject** : exports the full record objects as extraVars
* **noOutput** : prevent exporting
* **valueColumn** : [see more info the section about columns](https://github.com/ansibleguy76/ansibleforms/wiki/Multi-column-dropdowns)
* **placeholderColumn** : [see more info the section about columns](https://github.com/ansibleguy76/ansibleforms/wiki/Multi-column-dropdowns)
* **previewColumn** : [see more info the section about columns](https://github.com/ansibleguy76/ansibleforms/wiki/Multi-column-dropdowns)
* **columns** : [see more info the section about columns](https://github.com/ansibleguy76/ansibleforms/wiki/Multi-column-dropdowns)
* **pctColumns**: [see more info the section about columns](https://github.com/ansibleguy76/ansibleforms/wiki/Multi-column-dropdowns)
* **filterColumns**: [see more info the section about columns](https://github.com/ansibleguy76/ansibleforms/wiki/Multi-column-dropdowns)
* **ignoreIncomplete** : Do not add a dependency on the placeholder fields, but assume the expression can handle "undefined" values.
* **runLocal** : run the expression locally
* **sticky**: fixed table layout, now more dropdown

**Filtering : **  
You can just start typing when on a query field, filtering will happen automatically.

```yaml
  - type: query
    dbConfig:
      name: CONN1
      type: mysql   // options are mysql, mssql and postgres
    query: select name from cmdb.city
    name: city_name
    label: Select a city
    default: Amsterdam
    required: true
    multiple: true           # allow multiple values
    outputObject: true       # output full db-records instead of single values (single is first column)
  - type: query
    expression: "['item1','item2','item3','$(otherfield)']" # the expression
    name: expression1
    label: Select an item
    default:  # if multiple is true, you can assign an array for defaults.  defaults are always against the first column.
    - item1
    - item2
    required: true
    multiple: true           # allow multiple values
    outputObject: true       # output full json-objects instead of single values (single is first column)
    columns:                 # you can choose which columns are shown, but know that all values are outputted if `outputObject` is true
    - name
    - title
```
### Expression field
The expression field is by default a **read-only** field.  But the property `editable` can make the field writable.  
The expression can hold any type of information, array, objects, ...  And the output will takeover the information.
However, the expression field will only try to visualize the content of a string.  Of course you can choose to hide the expression field at all times, using the `hide`-property.
The expression field can be used in 2 ways.
* **[database query](https://github.com/ansibleguy76/ansibleforms/wiki/Database+Queries)** : you can use the `query` and `dbConfig` property to query a mysql, mssql server, postgres or mongodb.
* **[expression](https://github.com/ansibleguy76/ansibleforms/wiki/Expressions)** : you can use the `expression` property to create or retrieve data.  in this case the output of the expression can be any type.

The expression itself is **pure javascript**.  You can do inline javascript or you can use a function.
[Read more on security concerns about expressions](https://github.com/ansibleguy76/ansibleforms/wiki/Security-Concerns#expressions)
You can extend the functions with your own in the `custom.js` file.  You can have synchronous and asynchronous functions.
This allows you to retrieve any kind of data, whether it's reading a file or accessing a rest-api, or querying a foreign database.
You can run the expression locally in the browser for simple expressions.  This is faster and there is no limitation on the expression.

Advanced helper functions are available to query from rest for example.  
[Read more about expressions](https://github.com/ansibleguy76/ansibleforms/wiki/Expressions)  

*Extra Options:*
* **noOutput** : prevent exporting
* **default** : a default value in case the expression is undefined (or hidden due to dependencies)
* **ignoreIncomplete** : Do not add a dependency on the placeholder fields, but assume the expression can handle "undefined" values.
* **runLocal** : run the expression locally
* **editable** : will convert to text-field and allow overwrite

All text validation properties are possible.

```yaml
  - type: number
    name: numberfield
    label: Number
    default: '1'
    required: true
    minValue: 0
    maxValue: 10
  - type: expression
    hide: false
    name: multiply
    label: Multiply Example
    default: false
    expression: "$(numberfield)??0 * 100"  # any javascript expression, use `$(fieldname)` to reference a another field
  - type: expression
    hide: false
    name: multiply
    label: Multiply Example
    default: false
    expression: fnc.fnMyCustomFunction()      # a custom function can be used, but it must be written in the custom.js
  - type: expression
    hide: false
    name: pi
    default: ''
    label: The number PI
    expression: Math.PI                   # reference anything javascript has to offer out of the box
```

#### Editable expresssion
You want to overwrite the value of an expression ?  
Add the property `editable` and set it to `true`.  
This only works if the expression is at that moment a string.  
A edit pencil will appear.  

#### Allow incomplete
If your expression cannot be resolved, by the default the form will not validate.  
If you want to allow to validate the form, eventhough the expression is not complete, use the `ignoreIncomplete` property.

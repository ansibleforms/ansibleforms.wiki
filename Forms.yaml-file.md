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
A role has a name and a list of groups.  The idea is to create Role Base ACcess (RBAC).  The groups can either be local or ldap, and thus start with `local/` or `ldap/`.  The role "public" with an empty "groups" array is mandatory to allow public access.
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
# an exaple
forms:
  - name: Create a vm
    roles:                                         # reference to roles defined earlier
    - vmware
    description: Create a virtual machine
    help: |
      This Form creates a virtual machine.  it will connect to `vcenter`.  This help is Markdown
      so you can use **markdown** markup to highlight __certain words__.
    icon: computer                                 # a font awesome icon
    categories:                                    # reference to categories defined earlier
    - Demo
    - Vmware
    tileClass: has-background-success-light        # a bulma background color style (https://bulma.io)
    playbook: playbook_vm.yml                      # playbook to launch (only if type = ansible)
    inventory: inventory.yml                       # optional ansible inventory file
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
    image: https://picsum.photos/64                # an image url (can be base64)
    categories:                                    # reference to categories defined earlier
    - Demo
    - Vmware
    tileClass: has-background-danger               # a bulma background color style (https://bulma.io)
    template: remove_vm                            # template to launch (only if type = awx)
    inventory: inventory.yml                       # optional ansible inventory file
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
* **Expression** : a javascript expression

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
    regex: "^[a-zA-Z]*$"
    regexDescription: Must be alpha numeric
    icon: user
    help: A help message
```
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
    regex: "^(?=.*[a-z])(?=.*[A-Z])(?=.*[0-9])(?=.*[!@#\\$%\\^&\\*])"
    regexDescription: Must contain at least 1 numeric, 1 special, 1 upper and 1 lower
      character
    icon: lock
  - type: password
    name: mypassword_verify
    label: Verify Password
    default: ''
    sameAs: mypassword       # sameas-validation : value must be the same as the field 'password'
    icon: lock
```
### enum field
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
### multi enum field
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
### radio field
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
### checkbox field
```yaml
  - type: checkbox
    name: areyousure
    label: Confirmation
    default: false
    placeholder: are you sure?
```
### table field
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
### query field
The query field will create a powerfull dropdown box with multi-column and multiselect capabilities.
The query field can be used in 2 ways.
* **database query** : you can use the `query` and `dbConfig` property to query a mysql or mssql server.  
* **expression** : you can use the `expression` property to create data.  in this case the output of the expression can be :
    * **single item** : a single item like a string, integer, ...
    * **array of items** : an array of strings, integers, ...
    * **object** : a single javascript object like {"name":"ansibleforms","description":"is awesome"}
    * **array** of objects : an array of objects like [{"name":"ansibleforms","description":"is awesome"},{"name":"ansibleguy","description":"is the best"}]

The expression itself is **pure javascript**.  You can do inline javascript or you can use a function.  
[Read more on security concerns about expressions](https://github.com/ansibleguy76/ansibleforms/wiki/Security-Concerns#expressions)  
You can extend the functions with your own in the `default.js` file.  You can have synchronous and asynchronous functions.
This allows you to retrieve any kind of data, whether it's reading a file or accessing a rest-api, or querying a foreign database.

*Extra Options:*
* **multiple** : allow multiple/output array format
* **default** : see more info in the section "Default values"
* **outputObject** : exports the full record objects
* **noOutput** : prevent exporting
* **valueColumn** : see more info the section about columns
* **placeholderColumn** : see more info the section about columns
* **previewColumn** : see more info the section about columns
* **columns** : see more info the section about columns
* **ignoreIncomplete** : Do not add a dependency on the placeholder fields, but assume the expression can handle "undefined" values.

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
The expression field is always a **read-only** field.  
The expression can hold any type of information, array, objects, ...  And the output will takeover the information.  
However, the expression field will only try to visualize the content as a string.  Of course you can choose to hide the expression field at all times, using the `hide`-property.  
The expression itself is pure javascript.  

> But for security reasons not everything is allowed  
> [Read more about expressions and security](https://github.com/ansibleguy76/ansibleforms/wiki/Security-Concerns#expressions)

You can extend the functions with your own in the `default.js` file.  You can have synchronous and asynchronous functions.  
This allows you to retrieve all kinds of data, whether it's reading a file or accessing a rest-api, or querying a foreign database or manipulates data coming from other fields.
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
    expression: fn.fnMyCustomFunction()      # a custom function can be used, but it must be written in the default.js
  - type: expression
    hide: false
    name: pi
    default: ''
    label: The number PI
    expression: Math.PI                   # reference anything javascript has to offer out of the box
```
### Placeholders
Query and Expression fields can reference other fields in the form using the `$(field)` placeholder-format.  If the reference field is multicolumn, you can reference a column on using the format `$(field.column)`.
### Ignore placeholder errors
When using expressions (`query` or `expression` field), and you are using the javascript expression property, by default the field is set to "loading" if one or more placeholders cannot resolve.  
You can override this behaviour and have bad placeholders replaced by 'undefined', by setting the `ignoreIncomplete` property to true.  Of course your javascript expression will need to handle the undefined values and (as always) catch and log errors.
```yaml
- type: number
  name: numberfield
  label: Number
  default: '1'
  required: false
  minValue: 0
  maxValue: 10
- type: expression
  hide: false
  name: multiply
  label: Multiply Example
  default: false
  expression: "($(numberfield)??0)*100" # note the "??0", this defaults to 0 if numberfield is undefined
  ignoreIncomplete: true
```
### Dependencies
You can make fields dependent on others (make the visible/invisible)
```yaml
  - type: checkbox
    name: createstorage
    label: Storage
    default: true
    placeholder: Create Storage ?
  - type: query
    dbConfig: 
      name: CONN1
      type: mysql
    query: select name from storage.cluster
    name: cluster_name
    label: Select a cluster
    default: cluster1
    required: true
    dependencies:         # add a list of dependencies
    - name: createstorage # reference field it depends on
      values:             # values of the reference field that are valid
      - true
```
### Grouping fields
Using the group-property you can group fields together
```yaml
  - type: checkbox
    name: createstorage
    label: Storage
    group: Choices   # add to group 'Choices'
    default: true
    placeholder: Create Storage ?
  - type: checkbox
    name: showcmdb
    label: Cmdb
    group: Choices   # add to group 'Choices'
    default: false
    placeholder: Show CMDB information ?
```
### Modelling fields
You can decide the structure of the json-result by specifying the `model` property.
```yaml
  - type: text
    name: city_name
    label: City
    default: Amsterdam
    required: true
    model: cmdb.city       # this field will be exported as object cmdb.city -> "cmdb":{"city":"value"}
    group: CMDB
  - type: text
    name: datacenter_name
    label: Datacenter
    default: ''
    required: true
    model: cmdb.datacenter # this field will be exported as object cmdb.datacenter -> "cmdb":{"datacenter":"value"}
    group: CMDB
```
Together these two fields will become
```perl
  "cmdb":{
     "city":"_cityvalue_",
     "datacenter":"_datacentervalue_"
  }
```
### Cascaded dropdowns
Using the `$(fieldname)` placeholders you can create cascaded dropdown fields
The example below will show datacenters that below the selected city.  You can play with the property `placeholderColumn` on a query field to control the column that hold that placeholder value.  A placeholder can also reference a column using the `$(record.column)` notation.
```yaml
  - type: query
    dbConfig: 
      name: CONN1
      type: mysql
    query: select name from cmdb.city
    name: city_name
    label: Select a city
    default: Amsterdam
    required: true
    model: cmdb.city
    group: CMDB
  - type: query
    dbConfig: 
      name: CONN1
      type: mysql
    query: select datacenter.name from cmdb.datacenter,cmdb.city where datacenter.city_id=city.id
      and city.name='$(city_name)'
    name: datacenter_name
    label: Select a datacenter
    default: __auto__    # default can be "__auto__" (first item) or "__all__" (all items) or "__none__" (no default)
    multiple: true
    outputObject: true
    required: true
    model: cmdb.datacenter
    group: CMDB
```
### Multi-column queries
Using properties you can control (assuming your query has multiple columns) which column :
#### valueColumn property
holds the value
#### previewColumn property
is used as preview on the dropdown box
#### placeholderColumn property
is used for replacing $(field) placeholders

**The placeholderColumn can be replaced by referencing the column in the placeholder using a "dot"-notation like `$(city.id)`**
#### columns property
an array of columns to show in the dropdown
#### examples
```yaml
  - type: query
    dbConfig: 
      name: CONN1
      type: mysql
    query: select id,name,description from cmdb.city
    name: city
    label: Select a city
    default: Amsterdam         # evaluated against valueColumn
    required: true
    model: cmdb.city
    group: CMDB
    valueColumn: name          # we choose the name column as value for placeholders
    placeholderColumn: id      # we can reference the id by using $(city)
    previewColumn: description # when you select a value, the dropdown will show description
    columns:                   # we hide id
    - name
    - description
  - type: query
    dbConfig: 
      name: CONN1
      type: mysql
    query: select name from cmdb.datacenter where datacenter.city_id=$(city)
  # this cascaded dropdown will react using "id" as placeholder
  # or "query":"select name from cmdb.datacenter where datacenter.city_id=$(city.id)",  
  # or reference the column in the placeholder                            
    name: datacenter_name
    label: Select a datacenter
    default: __auto__         # default can be "__auto__" (first item) or "__all__" (all items) or "__none__" (no default)
    multiple: true
    outputObject: true
    required: true
    model: cmdb.datacenter
    group: CMDB
```
### Default values
Using query fields you can set default to
* **\_\_auto\_\_** : first item is selected
* **\_\_all\_\_** : all items are selected
* **\_\_none\_\_** : no item is selected
* **string** : a string value (selects based on the value of valueColumn or the first column (if valueColumn is not defined)
* **array** : an array of strings (same a string, but can select multiple items)

### Expressions
You can use javascript expressions to generate object-arrays.  
These will populate your dropdown boxes.

> Expression are limited for security reasons  
> [Read more below about expressions and security](https://github.com/ansibleguy76/ansibleforms/wiki/Security-Concerns#expressions)

#### Advanced functions
the default.js functions are loaded as the "fn." library, so you can access the function like fn.fnName
And know that you can always use placeholders in the expressions

```yaml
"fn.fnReadJsonFile('/tmp/file.json','.[].name')"

# fn.fnReadJsonFile(path,jq-expression)
# - path : path to json file
# - jq-expression : an optional jq-expression [About jq](https://stedolan.github.io/jq/), try it out with [jqplay](https://jsplay.org)

```

```yaml
"fn.fnRestBasic('get','https://resturl/api/','','MYREST','.records[].name','(a, b) => a.name< b.name && 1 || -1','x => {var tmp={};tmp.name=\"I love \" + x.name;return tmp}')"

# output : a full json object coming from rest, json transformed with jq, result sorted and transformed by javascript.

# fn.fnRestBasic(method,url,body,credentialname,jq-expression,sort-js,map-js)
# - method : get,post,put,delete
# - url : url to restapi (can for example contain a placeholder like 'https://$(serverfield.fqdn)/api/'
# - body : in case of post and put
# - credential-name : it will lookup the credentials as you have saved in the gui
# - jq-expression : an optional jq-expression [About jq](https://stedolan.github.io/jq/), try it out with [jqplay](https://jsplay.org)
# - sort-js : a sort javascript routine that will be run on the result as : result.sort(myroutine)
# - map-js : a map javascript routine that will be run on the result as : result.map(myroutine)

```

```yaml
"fn.fnGetNumberedName(['server001','server002','server005'],'server###','server001',false)"
# output : "server006"

"fn.fnGetNumberedName(['server001','server002','server005'],'server###','server001',true)"
# output : "server003"

"fn.fnGetNumberedName($(fieldlist),'server###','server001',true)"
# use another expression field as input for the array

# fn.fnGetNumberedName(array,pattern,default,fillgaps)
# This function searches for a numbered pattern in a list of string, increases the highest number and returns a name like the pattern
# - array : an array object, you can use a placeholder to an expression where you know it's an array
# - pattern : a string that hold the # as a digit
# - default : if no value is found, return this default
# - fillgaps : a boolean to indicate it can fill gaps in the numbers, 1,2,3,6 => 4

```
**Important** : Some function can be asynchronous (like rest calls), make sure you use async and await to wait for the results so that the javascript-eval() function waits a proper result.
### Passing credentials
The fieldtypes `text`, `password`, `expression` and `query` all support the property `asCredential` (boolean).  
If you set the property to true, the value of the field will be replaced with a credential object containing :
* host
* post
* user
* password

```yaml
  # examples
  fields:
    - type: text
      name: credential1
      default: __self__        # __self__ => will be the credentials of the ansibleforms database
      label: Credential 1
      asCredential: true
    - type: expression         # readonly
      name: credential2
      expression: "'CONN1'" 
      label: Credential 2
      asCredential: true
      hide: true               # hidden on the form
    - type: query
      dbConfig:
        type: mysql
        name: ANSIBLEFORMS_DATABASE  # make sure the db credentials exist
      name: credential3
      query: "SELECT name,description FROM AnsibleForms.credentials"  # create dropdownbox with stored credentials
      label: Credential 3
```
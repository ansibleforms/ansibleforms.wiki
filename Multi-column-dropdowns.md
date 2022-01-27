A database query (or expression) can return multiple columns/properties.  
You can control (assuming your query has multiple columns) these columns with the following properties :

#### valueColumn property
holds the value
#### previewColumn property
is used as preview on the dropdown box
#### placeholderColumn property
is used for replacing $(field) placeholders
#### pctColumns property
is used to visually show percent progress
#### filterColumns property
is used to for filtering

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
    query: select name, capacity_pct from cmdb.datacenter where datacenter.city_id=$(city)
  # this cascaded dropdown will react using "id" as placeholder
  # or "query":"select name from cmdb.datacenter where datacenter.city_id=$(city.id)",  
  # or reference the column in the placeholder                            
    name: datacenter_name
    label: Select a datacenter
    default: __auto__         # default can be "__auto__" (first item) or "__all__" (all items) or "__none__" (no default)
    multiple: true
    pctColumns
    - capacity_pct
    outputObject: true
    required: true
    model: cmdb.datacenter
    group: CMDB
```
#### default values
Using query fields you can set default to
* **\_\_auto\_\_** : first item is selected
* **\_\_all\_\_** : all items are selected
* **\_\_none\_\_** : no item is selected
* **string** : a string value (selects based on the value of valueColumn or the first column (if valueColumn is not defined)
* **array** : an array of strings (same a string, but can select multiple items)
#### sticky property
Using the property `sticky` and setting it to true, will make the selection-table permanent and remove the dropdown functionality.

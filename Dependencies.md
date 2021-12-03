Sometime you don't want to show a field (or part of a form) depending on the value of another field (often a checkbox).  
You can make fields dependent on others (make them visible/invisible) using the `dependencies`-property.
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

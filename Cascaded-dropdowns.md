Using the `$(fieldname)` placeholders you can create cascaded dropdown fields.  The placeholder can be used in a `query` or `expression` field using the `query` or `expression` property.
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
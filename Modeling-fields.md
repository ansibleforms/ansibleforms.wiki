Sometime your playbook expects data in a certain structure.  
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

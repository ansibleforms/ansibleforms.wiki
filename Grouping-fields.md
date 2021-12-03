Using the `group`-property you can group fields together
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
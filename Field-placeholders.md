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
You can add multiple field validations on a field.  

* **required** : available for all fieldtypes (even checkbox)
* **minValue** : Numeric fields
* **maxValue** : Numeric fields
* **minLength** : Text & Password fields
* **maxLength** : Text & Password fields
* **regex** : Text & Password fields
* **sameAs** : Text & Password fields / Ideal to verify input
* **notIn** : Text & Password fields
* **in** : Text & Password fields

`Regex` can have an extra validation description
```
  regex:
    expression: ^[a-z]*$
    description: Must be alfanumeric
```

`notIn` and `in` only works in combination with an expression field that holds an array.  
It's ideal to check for exising values, by first adding another expresssion-field with an array of existing values.
```
  notIn:
    field: another_expression_field_that_is_an_array
    description: This value already exists
```
  


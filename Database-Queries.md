Using the `query` and `dbConfig` property, you can query data from a database.  
This is available on `expression` and `query` fields.
```
   dbConfig: 
      name: NAME_OF_DATABASE_CONFIG_CREDENTIALS
      type: mysql|mssql|postgres|mongodb
   query: "SELECT * FROM ..."
```
Sure, you can create a text/password field to pass credentials.  
But better is to store credentials encrypted in the database and the retrieve them when needed.  
We just pass the "name" of the credentials to the backend where they are available for our playbook.  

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
      asCredential: true
```
The above credentials are now available in the playbook like this :
```yaml
  - name: connect to something
    no_log: true
    my_module:
      state: present
      name: AnsibleForms
      login_host: "{{ credential1.host}}"
      login_port: "{{ credential1.port}}"
      login_user: "{{ credential1.user }}"
      login_password: "{{ credential1.password }}"  
```
Of course you can choose whether you what part of the credentials you want to use.  Sometimes only user & password is sufficient.
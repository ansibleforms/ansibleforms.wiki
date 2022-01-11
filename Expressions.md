You can use javascript expressions to generate extravars, like object-arrays.  
They can either fill an expression field, but can also populate your dropdown boxes (query field).

> Expressions are limited for security reasons, when run on the server side
> [Read more about expressions and security](https://github.com/ansibleguy76/ansibleforms/wiki/Security-Concerns#expressions)

> Expressions can be run on the client side by adding the property `runLocal: true`  
> This is faster and it does not have the restrictions like expressions on serverside.  
> Local expressions are interesting for temporary processing or filtering

#### Advanced functions
the default.js functions are loaded as the "fn." library, so you can access the functions like fn.fnName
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
"fn.fnRestJwt('get','https://resturl/api/','','$(token)','.records[].name','(a, b) => a.name< b.name && 1 || -1','x => {var tmp={};tmp.name=\"I love \" + x.name;return tmp}')"

# output : a full json object coming from rest, json transformed with jq, result sorted and transformed by javascript.

# fn.fnRestJwt(method,url,body,token,jq-expression,sort-js,map-js)
# - method : get,post,put,delete
# - url : url to restapi (can for example contain a placeholder like 'https://$(serverfield.fqdn)/api/'
# - body : in case of post and put
# - token : it will be add as a Bearer Authorization header
# - jq-expression : an optional jq-expression [About jq](https://stedolan.github.io/jq/), try it out with [jqplay](https://jsplay.org)
# - sort-js : a sort javascript routine that will be run on the result as : result.sort(myroutine)
# - map-js : a map javascript routine that will be run on the result as : result.map(myroutine)

```

```yaml
"fn.fnRestAdvanced('get','https://resturl/api/','',{'mycustomheader','aaa'},'.records[].name','(a, b) => a.name< b.name && 1 || -1','x => {var tmp={};tmp.name=\"I love \" + x.name;return tmp}')"

# output : a full json object coming from rest, json transformed with jq, result sorted and transformed by javascript.

# fn.fnRestJwt(method,url,body,token,jq-expression,sort-js,map-js)
# - method : get,post,put,delete
# - url : url to restapi (can for example contain a placeholder like 'https://$(serverfield.fqdn)/api/'
# - body : in case of post and put
# - headers: an object of headers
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

#### Local expressions
What are local expressions good for ?  

 * Serverside expressions can not be multiline
 * Serverside expressions cannot contain brackets `()`, unless they are from the `fn.` functions library

But sometimes we need simple expressions like .replace() or .toUpperCase(), or other non-data-fetching-related manipulations.  
That is a perfect fit for running them locally.  
Just add the property : `runLocal: true`.  

#### Are expressions dangerous ?
Well, all automation code is at some level dangerous.  
It's up to the architect of course.  But note that server side expressions are limited and client side expressions are sandboxed within the browser, and the browser only leverages the api's, just like use them from an external script.  (api-docs, remember ?)
So it always comes down to : know what you are doing and double, triple test everything.
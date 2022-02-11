## HTTPS
The application can run with a custom https certificate.  Use the environement variables `HTTPS_KEY` and `HTTPS_CERT`.  
By default the docker-compose version comes with a 10yr valid self signed certificate stored in the persistent folder.

## Passwords
All passwords are hashed in the database and cannot be reverse engineered

## Credentials
All credentials are encrypted in the database using the environment variable `ENCRYPTION_SECRET` (which you can change)

## Client-Server traffic
The client-server traffic is authenticated using Json Web Tokens (jwt) with an accesstoken and refreshtoken.  
Use the environment variables `ACCESS_TOKEN_SECRET`, `ACCESS_TOKEN_EXPIRATION` and `ACCESS_TOKEN_REFRESH_EXPIRATION` to tune the expiration and the access token secret.

## Expressions
The expression part in query and expression fields is quite powerful as it can run simple and advanced pieces of javascript.
Under `/server/src/functions` there is a `default.js` file that you can extend with your own functions.
It already contains a couple of interesting and powerfull functions you can use and learn from.

### Code injections
Security first !  To avoid code injections the expression is sanitized
* No multiline expressions
* No multicommand expression (no ; allowed)
* No functions allowed (apart from the builtin ones starting with `fn.fn` from the libarary)
* No access to the process variables (which are the only global variables that can be read)

### Run locally
You can choose to run expressions locally (`runLocal: true`).  
This removes the limitations from above, but know you are running within the sandbox of the browser.  
Local expressions are perfect for fast string manipulations or temporary manipulations.

### Logging
When evaluating expressions and queries, the query or expression and the returning results can be logged in the backend.  Use the field-property `noLog: true` to disable logging for these fields.
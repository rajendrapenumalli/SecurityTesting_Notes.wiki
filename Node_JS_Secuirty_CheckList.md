### Configuration Management Security HTTP Headers
There are some security-related HTTP headers that your site should set. These headers are:

Strict-Transport-Security enforces secure (HTTP over SSL/TLS) connections to the server
1. X-Frame-Options provides clickjacking protection
1. X-XSS-Protection enables the Cross-site scripting (XSS) filter built into most recent web browsers
1. X-Content-Type-Options prevents browsers from MIME-sniffing a response away from the declared content-type
1. Content-Security-Policy prevents a wide range of attacks, including Cross-site scripting and other cross-site injections


### Cookie Flags
The following is a list of the attributes that can be set for each cookie and what they mean:

* secure - this attribute tells the browser to only send the cookie if the request is being sent over HTTPS.
* HttpOnly - this attribute is used to help prevent attacks such as cross-site scripting, since it does not allow the cookie to be accessed via JavaScript.

Referennces:
* https://blog.risingstack.com/node-js-security-checklist/
* https://docs.spring.io/spring-security/site/docs/5.0.x/reference/html/headers.html
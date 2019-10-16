* All API request Must use valid scheme(https) 
* All API request Must have authorisation token/session/bearer token
### GET Requests
* no body present
* should have 'accept' header with valid type like 'application/json' Accept: */*, but this is not recommended.
### PUT Requests
* PUT requests MUST specify the Content-Type of the body
* PUT requests MUST specify the Content-Length of the body
* PUT request type size MUST match the specified Content-Type
* PUT request body size MUST match the specified Content-Length
* PUT requests over 1MB in size SHOULD use Chunked-Transfer encoding and 100-Continue
### POST Requests
* POST requests MUST specify the Content-Type of the body
* POST requests MUST specify the Content-Length of the body
* POST request type size MUST match the specified Content-Type
* POST request body size MUST match the specified Content-Length, unless Chunked-Transfer is used
* POST requests with Chunked-Transfer encoding MUST specify the Content-Length of each chunk
* POST requests over 1MB in size SHOULD use Chunked-Transfer encoding and 100-Continue
### Multi-part POST requests
* Attachment names MUST be unique
* Attachments MUST specify a Content-Type and Content-Length
* Attachment length MUST match the specified Content-Length
* Attachment type MUST match the specified Content-Type
### DELETE Requests
* DELETE requests MUST NOT contain a body, expect when the body is a query string.
* DELETE requests SHOULD include an Accept header that includes the type returned by the API as acceptable (most APIs return application/json). Omitting the Accept header is interpreted as Accept: */*, but this is not recommended.
### TLS Security
Requests must use TLS v1.2 protocol. We continually update our TLS policies to maintain a grade of A- of better from SSL Labs. Requests that specify weaker TLS security are rejected.




### References:
* https://voicebase.readthedocs.io/en/v3/how-to-guides/https-request-security.html#all-requests
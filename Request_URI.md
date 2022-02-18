# Form of URI
According to RFC7230 section 5.3 request target: there are 4 formats for the request-target:\
- origin-form (most common form, a request directly to an origin server => applicable in our webserv implementation)
- absolute-form (proxy server)
- authority-form (CONNECT method only)
- asterisk-form (OPTION method only)
## origin-form
origin-form = absolute-path [ "?" query ]\
### example
> client request:
> http://www.example.org/where?q=now 
> http header file: 
> GET /where?q=now HTTP/1.1
> Host: www.example.org 
### requirement
- client must send only the absolute path and query components as the request-target
- if the target URI's path component is empty, the client must send "/". A host header field is also sent. 
## component - absolute-path
### components
> path-absolute = "/" [segment-nz * ("/" segment)]\
> segment = *pchar\
> segment-nz = 1 * pchar\
> pchar = unresearved / pct-encoded / sub-delims/ ":" / "@"
unreserved
- unreserved  = ALPHA / DIGIT / "-" / "." / "_" / " ̃"
- the encoding characters should be decoded at this moment during parsing (tested by postman request localhost/ind%65x.html)
pct-encoded (not needed as it has been decoded during the process of normalisation from browser except unreserved)
sub-delims (??do we need to handle this?)
- sub-delimis = "!" "$" "&" "'" "(" ")" "*" "+" "," ";" "="
### decoding
after parsing based on the general delimiters, the pct-encoded characters should be decoded 

- termination delimiter: "?" | "#" | end of the URI
- must begin with "/", but not "//"


## http URL
http_URL = "http:" "//" host [ ":" port ] [ abs_path [ "?" query ]]
- if the port is empty, port 80 is assumed
- the use of IP addresses should aoivded
- if abs_path not present, it must be given as "/" as request-URI
- comparison of host name, scheme names must be case-insensitive {**Action**: parse all the char into small character}
- characters in the reserved / unsafe sets are equivalent to "% HEX HEX"encoding {**Action**: search for %, and convert the hex code}
e.g. these URIs are equivalent
      http://abc.com:80/~smith/home.html
      http://ABC.com/%7Esmith/home.html
      http://ABC.com:/%7esmith/home.html


## Request-URI (4 options)
Request-URI = "*" | absoluteURI | abs_path | authority
### "*"
Means the request does not apply to a particular resource, but to the server itself. And **it is only allowed when the method used does not necessarily apply to a resource. **
e.g. OPTIONS * HTTP/1.1
### absoluteURI
This is required when the request made to a proxy. 
e.g. GET http://www.w3.org/pub/WWW/TheProject.html HTTP/1.1
### abs_path(most common)
Cannot be empty | at least "/" (the server root), if none is present in the original URI. {**Action**: if null in URI, replace with "/"}
e.g. GET /pub/WWW/TheProject.html HTTP/1.1
     Host: www.w3.org
### authority (do not to deal, as it is only used by CONNECT method)

## Implementation rules
1. empty path component = " / "
2. no port value = port "80"
3 scheme names: case-insensative => parse all in the small character
4. % means to convert the HEX code into character
5. 

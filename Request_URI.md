## Request-URI (4 options)
Request-URI = "*" | absoluteURI | abs_path | authority
### "*"
Means the request does not apply to a particular resource, but to the server itself. And **it is only allowed when the method used does not necessarily apply to a resource. **
e.g. OPTIONS * HTTP/1.1
### absoluteURI
t

# CGI(common gateway interface)
**What is:** In computing, Common Gateway Interface (CGI) is an interface specification that enables web servers to execute an external program, typically to process user requests.\
Such programs are often written in a scripting language and are commonly referred to as CGI scripts, but they may include compiled programs.
A typical use case occurs when a Web user submits a Web form on a web page that uses CGI.\
**Where to find:** The form's data is sent to the Web server within an HTTP request with a URL denoting a CGI script.\
**How does it work:** The Web server then launches the CGI script in a new computer process, passing the form data to it. The output of the CGI script, usually in the form of HTML, is returned by the script to the Web server, and the server relays it back to the browser as its response to the browser's request.

### CGI applications
https://www.oreilly.com/openbook/cgi/ch01_02.html
- processing forms: can be used to collect information from user(simple) / process complex user search and return documents that match the user selection criteria
- gateway to database: form queries(e.g. SQL) to read the information within the database and send the information to the client
- virtual documents: create virtual document on the fly in response to user's information request

### Internal working of CGI
**How does server recognise CGI**: Most servers expect CGI programs and scripts to reside in a special directory, usually called cgi-bin, and/or to have a certain file extension. When a server recognises that the address being requested is a CGI program, the server does not return the file contents verbatim. Instead, the server tries to execute the program.
In our case, the subject mentioned that our server need to execute CGI based on certain extension. (e.g. php)

## Implementation of CGI
### Identification of CGI from client request
- According to the subject, execute CGI should be based on certain file extension(e.g. .php).
- We won't call the CGI directly, use the full path as PATH_INFO. This variable specifies a path to be interpreted by the CGI script. It identifies the resource or sub-resource to be returned by the CGI script, and is derived from the portion of the URI path hierarchy following the part that identifies the script itself. Unlike a URI path, the PATH_INFO is not URL-encoded, and cannot contain path-segment parameters. A PATH_INFO of “/” represents a single void path segment.
> path-segment parameters = ";" param \
example: http://www.example.com/first-segment;f1=WWW/second-segment;s1=1;s2=2/index.html;i1=100;abc=200?type=HelloWorld \
first segment parameter is f1, second segment is s1 and s2. Third segment param is i1, abc
* case-sensative
* 

### Processing CGI request
- Script selection: 
- How to handle accept uploaded files and configure where they should be saved
> POST method \
the script must check the CONTENT_LENGTH before read the attached message body \
should check the CONTENT_TYPE before processing it ??what to check

> GET & HEAD method \
the server should treat the query-string as a search-string and parse it into words, using the rules \
After parsing, each search-word is URL-decoded, added to the command line argument list \
If the server cannot create any part of the argument list, then the server must not generate any command line information. e.g. number of the arguments greater than OS or server limits, or one of the words not representable as an argument \
The script SHOULD check to see if the QUERY_STRING value contains an unencoded “=” character, and SHOULD NOT use the command line arguments if it does. [error checking?? when ?a=b=c this is not qualified to go into command line arguments]

### Convert CGI response into the response to client





1. to run the program, we need the absolute path for the program, any parameter, and ENV. 
absolute path = root (in config file) + path (parsed in URI)






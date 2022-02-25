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


1. to run the program, we need the absolute path for the program, any parameter, and ENV. 
absolute path = root (in config file) + path (parsed in URI)






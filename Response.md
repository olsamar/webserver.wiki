### GET & HEAD

> Serves different static content like html, jpeg, json, pdf as well as directories.

We need a path to the requested file or directory. For our project it is the root information coming from matched virtual server and location block plus the path parsed from the URI

> file_path = get (root + URI)

1. Check if the file exists
2. If it's a directory
    1. search for an index page & if found, serve the file
    2. if no index page found, it means directory listing
        1. if autoindex is on, serve the directory
        2. else, return forbidden error
3. If it's not a directory = it's a file
    1. serve the file

### DELETE

In order to delete the file, again we need a path to the requested file or directory. 

1. Check if the file exists
2. Check if it's a regular file allowing only normal files to be removed
3. Unlink the file
4. Return an html page indicating that the file has been deleted
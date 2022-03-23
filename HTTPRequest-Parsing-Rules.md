## General Rules

-   **US-ASCII octets.**
-   For a larger request message MUST respond with an appropriate **4xx(Client Error)** status code. 
    Most servers will return **413 Entity Too Large.**

    We're limiting: (will be reviewed later)
    -   8000 for the whole request body
    -   2000 for request_target(uri)
    -   4000 for a header 
## Request Line

-  **request-line**  = *method SP request-target SP HTTP-version CRLF*
-  **no whitespace is allowed in the three components.** Recipients typically parse the request-line into its component parts
   by splitting on whitespace
-  **A recipient SHOULD NOT attempt to autocorrect and then process the request without a redirect**
-  A server that receives a **method longer** than any that it implements SHOULD respond with a **501(Not Implemented)** status code.
-  If the **request-target(uri) is longer* than any URI it wishes to parse it MUST respond with a **414 (URI Too Long)**


## Header Fields

-   **header-field** = *field-name ":" OWS field-value OWS (OWS - optional whitespace)*
-   **No whitespace is allowed between the header field-name and colon.** A
    server MUST reject any received request message that contains
    whitespace between a header field-name and colon with a response code
    of **400 (Bad Request)**.
-   **A value might be surrounded by OWS.** A single SP preceding the field-value
    is preferred for consistent readability by humans.
    The field value does not include any leading or trailing whitespace:
    OWS occurring before the first non-whitespace octet of the field value
    or after the last non-whitespace octet of the field value ought to be excluded by
    parsers when extracting the field value from a header field.
-   **Line folding not allowed except within the message/http media type**
    (Section 8.3.1). The recipient must respond with 400 (Bad Request), preferably with a representation
    explaining that obsolete line folding is unacceptable,
    A client MAY discard or truncate received header fields that are
    larger than the client wishes to process if the field semantics are
    such that the dropped value(s) can be safely ignored without changing
    the message framing or response semantics.
-   **Accept-Language** : The server possibly can send back a 406 (Not Acceptable) error code when unable to serve content in a matching 
    language. However, such a behavior is rarely implemented for a better user experience, and servers often ignore the header in such 
     cases.

## Message body

-   **Transfer-Encoding header is present and chunked transfer coding is not the final encoding**,
    the message body length cannot be determined reliably; the server MUST respond with the **400 status code** and then close the connection.
-   The server MUST respond with a **400 status code** if **no Transfer-Encoding** and : 
     - either **multiple Content-Length header fields having differing field-values**
     - **single Content-Length header field having an invalid value**
-   A server MAY reject a **request that contains a message body but not a Content-Length** by responding with **411 (Length Required).**
-   For a request with a **too short Content-length** the remaining data will be interpreted as **another HTTP request** on the same connection.

### Chunked:
 - **Trailer Part**: 
   A sender **MUST NOT** generate a trailer that contains a field necessary
   for message framing fields. SO the following are disallowed:
    - message framing headers (e.g., **Transfer-Encoding and Content-Length**),
    - routing headers (e.g., **Host**),
    - request modifiers (e.g., **controls and conditionals, like Cache-Control, Max-Forwards, or TE**),
    - authentication headers (e.g., **Authorization or Set-Cookie**),
    - **Content-Encoding, Content-Type, Content-Range, and Trailer** itself.

   A recipient **MUST ignore (or consider as an error) any fields that are
   forbidden to be sent in a trailer**
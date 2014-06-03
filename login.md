From [RFC 5730, section 2.9.1.1](http://tools.ietf.org/html/rfc5730) (differences are marked with `(!)` and explained in detail in [implementation notes](#implementation-notes)):

```
The EPP <login> command is used to establish a session with an EPP
   server in response to a greeting issued by the server.  A <login>
   command MUST be sent to a server before any other EPP command to
   establish an ongoing session.  A server operator MAY limit the number
   of failed login attempts N, 1 <= N <= infinity, after which a login
   failure results in the connection to the server (if a connection
   exists) being closed.

   A client identifier and initial password MUST be created on the
   server before a client can successfully complete a <login> command.
   The client identifier and initial password MUST be delivered to the
   client using an out-of-band method that protects the identifier and
   password from inadvertent disclosure.

   In addition to the standard EPP command elements, the <login> command
   contains the following child elements:

   -  A <clID> element that contains the client identifier assigned to
      the client by the server.

   -  A <pw> element that contains the client's plain text password.
      The value of this element is case sensitive.

   -  An OPTIONAL <newPW> element that contains a new plain text
      password to be assigned to the client for use with subsequent
      <login> commands.  The value of this element is case sensitive.

(!)-  An <options> element that contains the following child elements:

      -  A <version> element that contains the protocol version to be
         used for the command or ongoing server session.

      -  A <lang> element that contains the text response language to be
         used for the command or ongoing server session commands.

      The values of the <version> and <lang> elements MUST exactly match
      one of the values presented in the EPP greeting.

(!)-  A <svcs> element that contains one or more <objURI> elements that
      contain namespace URIs representing the objects to be managed
      during the session.  The <svcs> element MAY contain an OPTIONAL
      <svcExtension> element that contains one or more <extURI> elements
      that identify object extensions to be used during the session.
```

### Implementation notes
 * `<options>` element is not required (nor supported).
 * `<objURI>` child elements within `<svcs>` element are not required (nor supported).
 * `<svcExtension>` element is optional and there is no need to use it explicitly if extension elements are included in EPP request. However, there are certain cases where EPP responses are expected to return additional extension-based information, even if there was no extension elements in EPP requests (e.g. [[Fee-domain:delete]]). In such cases, the extension in question must be explicitly selected using `<svcExtension>` element.

### Example request
 * [Login request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/login_request.xml)

### Example responses
 * [Login succcessful response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/generic_successful_response.xml)
 * [Login failed response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/login_failed_response.xml)

### See also
 * [[logout]]
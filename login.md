From [RFC 5730](http://tools.ietf.org/html/rfc5730#page-20):

```
The EPP <login> command is used to establish a session with an EPP
   server in response to a greeting issued by the server.  A <login>
   command MUST be sent to a server before any other EPP command to
   establish an ongoing session.
   
   -  A <clID> element that contains the client identifier assigned to
      the client by the server.

   -  A <pw> element that contains the client's plain text password.
      The value of this element is case sensitive.

   -  An OPTIONAL <newPW> element that contains a new plain text
      password to be assigned to the client for use with subsequent
      <login> commands.  The value of this element is case sensitive.

   -  An OPTIONAL <svcs> with <svcExtension> child element that contains one or more <extURI> elements
      that identify object extensions to be used during the session.
      
   -  An OPTIONAL <clTRID> (client transaction identifier) element that
      MAY be used to uniquely identify the command to the client.
      Clients are responsible for maintaining their own transaction
      identifier space to ensure uniqueness.
```

Implementation notes:
 * `<options>` element is not required (nor supported).
 * `<objURI>` child elements within `<svcs>` element are not required (nor supported).
 * `<clTRID>` element is optional, but it is highly recommended to use it in the requests.

Example request:
 * [Login request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/login_request.xml)

Example response:
 * [Login succcessful response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/generic_successful_response.xml)
 * [Login failed response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/login_failed_response.xml)

See also:
 * [[Logout Command]]
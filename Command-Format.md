From [RFC 5730](http://tools.ietf.org/html/rfc5730) (section 2.5) - differences are marked with `(!)` and explained in detail in [implementation notes](.#Implementation_notes):

```
An EPP client interacts with an EPP server by sending a command to
   the server and receiving a response from the server.  In addition to
   the standard EPP elements, an EPP command contains the following
   elements:

   -  A command element whose tag corresponds to one of the valid EPP
      commands described in this document.  The command element MAY
      contain either protocol-specified or object-specified child
      elements.

   -  An OPTIONAL <extension> element that MAY be used for server-
      defined command extensions.

(!)-  An OPTIONAL <clTRID> (client transaction identifier) element that
      MAY be used to uniquely identify the command to the client.
      Clients are responsible for maintaining their own transaction
      identifier space to ensure uniqueness.
```

### Implementation notes:
 * `<clTRID>` element is optional, but it is highly recommended to use it in the requests.

### Example request:
 * [Generic request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/generic_command_request.xml)

### See also:
 * [[Response Format]]
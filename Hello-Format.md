From [RFC 5730](http://tools.ietf.org/html/rfc5730#page-8):

```
EPP MAY be carried over both connection-oriented and connection-less
   transport protocols.  An EPP client MAY request a <greeting> from an
   EPP server at any time between a successful <login> command and a
   <logout> command by sending a <hello> to a server.  Use of this
   element is essential in a connection-less environment where a server
   cannot return a <greeting> in response to a client-initiated
   connection.  An EPP <hello> MUST be an empty element with no child
   elements.
```

The implementation follows [RFC 5730](http://tools.ietf.org/html/rfc5730#page-8) specification.

Example request:
* [Hello request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/hello_request.xml)

Example response:
* See [[Greeting Format]]
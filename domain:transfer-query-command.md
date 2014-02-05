``<domain:transfer>`` provides a ``query`` operation which allows to determine the status of both pending and completed transfer requests. Command has been implemented based on the [RFC 5731, section 3.1.3](http://tools.ietf.org/html/rfc5731#section-3.1.3)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/domain/transfer/query).

===

Quoting, the previously mentioned RFC:

```
   The EPP <transfer> command provides a query operation that allows a
   client to determine the real-time status of pending and completed
   transfer requests.  In addition to the standard EPP command elements,
   the <transfer> command MUST contain an "op" attribute with value
   "query".
```



### Request Structure
In addition to the standard EPP elements, ``<transfer>`` commands with an ``op`` of ``query`` commands MUST have:

* a ``<domain:name>`` element that contains the fully qualified name of the domain object to be queried.
* an OPTIONAL ``<domain:authInfo>`` element that contains authorization
      information associated with the domain object or authorization
      information associated with the domain object's registrant or
      associated contacts.  
    * An OPTIONAL ``roid`` attribute MUST be used to
      identify the registrant or contact object if and only if the given
      authInfo is associated with a registrant or contact object, and
      not the domain object itself.  If this element is not provided or
      if the authorization information is invalid, server policy
      determines if the command is rejected or if response information
      will be returned to the client.


### Response Structure
As stated in the RFC:

```
When a <transfer> query command has been processed successfully, the
   EPP <resData> element MUST contain a child <domain:trnData> element
   that identifies the domain namespace.  The <domain:trnData> element
   contains the following child elements:

   -  A <domain:name> element that contains the fully qualified name of
      the domain object.

   -  A <domain:trStatus> element that contains the state of the most
      recent transfer request.

   -  A <domain:reID> element that contains the identifier of the client
      that requested the object transfer.

   -  A <domain:reDate> element that contains the date and time that the
      transfer was requested.

   -  A <domain:acID> element that contains the identifier of the client
      that SHOULD act upon a PENDING transfer request.  For all other
      status types, the value identifies the client that took the
      indicated action.

   -  A <domain:acDate> element that contains the date and time of a
      required or completed response.  For a PENDING request, the value
      identifies the date and time by which a response is required
      before an automated response action will be taken by the server.
      For all other status types, the value identifies the date and time
      when the request was completed.

   -  An OPTIONAL <domain:exDate> element that contains the end of the
      domain object's validity period if the <transfer> command caused
      or causes a change in the validity period.
```

===

### Examples of valid requests
**Please note**: processing of ``<domain:transfer>`` requests with ``op`` attribute equal to ``query`` is dependent on whether the client who is sending the request has provided the auth info for given domain.

**request without authorization details (from sponsoring client), omitting hosts attribute:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/info_without_authorization.xml)

    In this case we are sending ``<domain:info>`` for a domain, omitting ``hosts`` attribute. Also, let's assume that the registrar who is sending this request, is the sponsoring client of this domain.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/info_without_authorization_response.xml)

    After successfully processing the request, server will respond with a response containing response code ``1000``, giving all information currently present in the registry, along with the authorization code for this domain. Even though user wasn't asking for the details about hosts, by default, all of those had been returned.


===

### Examples of invalid requests


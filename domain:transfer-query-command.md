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
When an <info> command has been processed successfully, the EPP
   <resData> element MUST contain a child <domain:infData> element that
   identifies the domain namespace.  Elements that are not OPTIONAL MUST
   be returned; OPTIONAL elements are returned based on client
   authorization and server policy. The <domain:infData> element
   contains the following child elements:

   -  A <domain:name> element that contains the fully qualified name of
      the domain object.

   -  A <domain:roid> element that contains the Repository Object
      IDentifier assigned to the domain object when the object was
      created.

   -  Zero or more OPTIONAL <domain:status> elements that contain the
      current status descriptors associated with the domain.

   -  If supported by the server, one OPTIONAL <domain:registrant>
      element and one or more OPTIONAL <domain:contact> elements that
      contain identifiers for the human or organizational social
      information objects associated with the domain object.

   -  An OPTIONAL <domain:ns> element that contains the fully qualified
      names of the delegated host objects or host attributes (name
      servers) associated with the domain object.  See Section 1.1 for a
      description of the elements used to specify host objects or host
      attributes.

   -  Zero or more OPTIONAL <domain:host> elements that contain the
      fully qualified names of the subordinate host objects that exist
      under this superordinate domain object.

   -  A <domain:clID> element that contains the identifier of the
      sponsoring client.

   -  An OPTIONAL <domain:crID> element that contains the identifier of
      the client that created the domain object.

   -  An OPTIONAL <domain:crDate> element that contains the date and
      time of domain object creation.

   -  An OPTIONAL <domain:exDate> element that contains the date and
      time identifying the end of the domain object's registration
      period.

   -  An OPTIONAL <domain:upID> element that contains the identifier of
      the client that last updated the domain object.  This element MUST
      NOT be present if the domain has never been modified.

   -  An OPTIONAL <domain:upDate> element that contains the date and
      time of the most recent domain-object modification.  This element
      MUST NOT be present if the domain object has never been modified.

   -  An OPTIONAL <domain:trDate> element that contains the date and
      time of the most recent successful domain-object transfer.  This
      element MUST NOT be provided if the domain object has never been
      transferred.

   -  An OPTIONAL <domain:authInfo> element that contains authorization
      information associated with the domain object.  This element MUST
      only be returned if the querying client is the current sponsoring
      client or if the client supplied valid authorization information
      with the command.
```

With the current server policy, **no information will be provided** if the requesting client is not the sponsoring client, nor any authorization information has been given. In this case, user will be presented with error **``2201`` (``authorization error``)**.

===

### Examples of valid requests
**Please note**: processing of ``<domain:info>`` requests is dependent on whether the client who is sending the request is the sponsoring client of given domain or not. As this information is not directly visible in the requests, all of the examples below had been annotated whether that request would have been sent by the sponsoring client or not.

**request without authorization details (from sponsoring client), omitting hosts attribute:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/info_without_authorization.xml)

    In this case we are sending ``<domain:info>`` for a domain, omitting ``hosts`` attribute. Also, let's assume that the registrar who is sending this request, is the sponsoring client of this domain.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/info_without_authorization_response.xml)

    After successfully processing the request, server will respond with a response containing response code ``1000``, giving all information currently present in the registry, along with the authorization code for this domain. Even though user wasn't asking for the details about hosts, by default, all of those had been returned.


===

### Examples of invalid requests


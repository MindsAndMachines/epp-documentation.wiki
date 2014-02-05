``<domain:info>`` query command has been implemented based on the [RFC 5731, section 3.1.2](http://tools.ietf.org/html/rfc5731#section-3.1.2)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/domain/info).

===

Quoting, the previously mentioned RFC:

```
The EPP <info> command is used to retrieve information associated
with a domain object.  The response to this command MAY vary
depending on the identity of the querying client, use of
authorization information, and server policy towards unauthorized
clients.  If the querying client is the sponsoring client, all
available information MUST be returned.  If the querying client is
not the sponsoring client but the client provides valid authorization
information, all available information MUST be returned.  If the
querying client is not the sponsoring client and the client does not
provide valid authorization information, server policy determines
which OPTIONAL elements are returned.
```

As stated above, if the requesting client has provided authorization details for the domain or if he is the sponsoring client for this domain, all information from the registry will be returned. If this is not the case, then response will **not** contain the following details:
* ``<domain:authInfo>``



### Request Structure
In addition to the standard EPP elements, ``<info>`` commands MUST have:

* a ``<domain:name>`` element that contains the fully qualified name of the domain object to be queried.  An OPTIONAL ``hosts`` attribute is available to control return of information describing hosts related to the domain object.  
    * A value of ``all`` (the default, which MAY be absent) returns information describing both subordinate and delegated hosts.  
    * A value of ``del`` returns information describing only delegated hosts.  
    * A value of ``sub`` returns information describing only subordinate hosts.
    * A value of ``none`` returns no information describing delegated or subordinate hosts.

* an OPTIONAL ``<domain:authInfo>`` element that contains authorization information associated with the domain object or authorization information associated with the domain object's registrant or associated contacts.  
    * an OPTIONAL ``roid`` attribute MUST be used to identify the registrant or contact object if and only if the given authInfo is associated with a registrant or contact object, and not the domain object itself.  If this element is not provided or if the authorization information is invalid, server policy determines if the command is rejected or if response information will be returned to the client.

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

**request without authorization details (from sponsoring client), asking about all hosts:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/info_without_authorization_all_hosts.xml)

    In this case we are sending ``<domain:info>`` for a domain, asking for all details about hosts. Also, let's assume that the registrar who is sending this request, is the sponsoring client of this domain.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/info_without_authorization_all_hosts_sponsoring_client_response.xml)

    After successfully processing the request, server will respond with a response containing response code ``1000``, giving all information currently present in the registry, along with the authorization code for this domain.
    
**request without authorization details (from sponsoring client), asking about delegated hosts:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/info_without_authorization_delegated_hosts.xml)

    In this case we are sending ``<domain:info>`` for a domain, asking for only details about delegated hosts. Also, let's assume that the registrar who is sending this request, is the sponsoring client of this domain (as no authorization information has been provided in the request).

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/info_without_authorization_delegated_hosts_sponsoring_client_response.xml)

    After successfully processing the request, server will respond with a response containing response code ``1000``, giving all information currently present in the registry except the details about subordinate hosts. Because the requesting client is a sponsoring client of this domain, even though no ``<domain:authInfo>`` has been provided in the request, it will be present in the response.

**request without authorization details (from sponsoring client), asking about subordinate hosts:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/info_without_authorization_subordinate_hosts.xml)

    In this case we are sending ``<domain:info>`` for a domain, asking for only details about subordinate hosts. Also, let's assume that the registrar who is sending this request, is the sponsoring client of this domain (as no authorization information has been provided in the request).

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/info_without_authorization_subordinate_hosts_response.xml)

    After successfully processing the request, server will respond with a response containing response code ``1000``, giving all information currently present in the registry except the details about delegated hosts (name servers). Because the requesting client is a sponsoring client of this domain, even though no ``<domain:authInfo>`` has been provided in the request, it will be present in the response.

**request without authorization details (from sponsoring client), without any hosts in the response:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/info_without_authorization_no_hosts.xml)

    In this case we are sending ``<domain:info>`` for a domain, asking for only details the domain and no details about any hosts. Also, let's assume that the registrar who is sending this request, is the sponsoring client of this domain (as no authorization information has been provided in the request).

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/info_without_authorization_no_hosts_response.xml)

    After successfully processing the request, server will respond with a response containing response code ``1000``, giving all information currently present in the registry except the details about delegated nor subordinate hosts. Because the requesting client is a sponsoring client of this domain, even though no ``<domain:authInfo>`` has been provided in the request, it will be present in the response.

**request without authorization details (from non-sponsoring client), asking about all hosts:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/info_without_authorization_all_hosts.xml)

    In this case we are sending ``<domain:info>`` for a domain, asking for all details about hosts. Also, let's assume that the registrar who is sending this request, is **not** the sponsoring client of this domain. 

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/info_without_authorization_all_hosts_nonsponsoring_client_response.xml)

    Server will respond with an EPP error **``2201`` (``authorization error``)**, stating that the requesting client cannot view any details of given domain as no authorization information has been provided, plus - he is not the sponsoring client.

**request with authorization details (from non-sponsoring client), asking about all hosts:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/info_with_authorization_non_sponsoring_client.xml)

    In this case we are sending ``<domain:info>`` for a domain, asking for all details about hosts. Request is being sent by a non-sponsoring client, but a client is providing **valid** ``authInfo`` for given domain. 

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/info_with_authorization_non_sponsoring_client_response.xml)

    After successfully processing the request, server will respond with a response containing response code ``1000``, giving all information currently present in the registry.

===

### Examples of invalid requests

**request with multiple domain names:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/invalid_info_multiple_domains.xml)

    In this case we are sending ``<domain:info>`` for a domain, asking for details about two domains. As per RFC spec, **exactly** one name needs to be provided.  

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/invalid_info_multiple_domains_response.xml)

    Server is responding with error **``2001``** (**``command syntax error``**), stating that one name was expected and more than that are provided. 

**request with invalid ``hosts`` attribute:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/invalid_info_wrong_hosts_value.xml)

    In this case we are sending ``<domain:info>`` for a domain and passing invalid value to the ``hosts`` attribute.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/info/invalid_info_wrong_hosts_value_response.xml)

    Server is responding with error **``2001``** (**``command syntax error``**), stating that ``hosts`` attribute value is invalid.
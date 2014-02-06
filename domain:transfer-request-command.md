``<domain:transfer>`` provides a ``request`` operation which allows to request the transfer of a domain. Command has been implemented based on the [RFC 5731, section 3.2.4](http://tools.ietf.org/html/rfc5731#section-3.2.4), and the overall concept of transferring objects is described in [RFC 5730, 2.9.3.4](http://tools.ietf.org/html/rfc5730#section-2.9.3.4)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/domain/transfer/request).

===

Quoting, the previously mentioned RFCs:

```
   The EPP <transfer> command is used to manage changes in client
   sponsorship of an existing object.  Clients can initiate a transfer
   request, cancel a transfer request, approve a transfer request, and
   reject a transfer request using the "op" command attribute.

   A client who wishes to assume sponsorship of a known object from
   another client uses the <transfer> command with the value of the "op"
   attribute set to "request".

   (...)

   Once a transfer request has been received by the server, the server
   MUST notify the current sponsoring client of the requested transfer
   either by queuing a service message for retrieval via the <poll>
   command or by using an out-of-band mechanism to inform the client of
   the request.
```



### Request Structure
In addition to the standard EPP elements, ``<transfer>`` commands with an ``op`` of ``request`` commands MUST have:

* a ``<domain:name>`` element that contains the fully qualified name of the domain object to be queried.
* an OPTIONAL ``<domain:period>`` element that contains the number of
      units to be added to the registration period of the domain object
      at completion of the transfer process.  This element can only be
      used when a transfer is requested, and it MUST be ignored if used
      otherwise.  The number of units available MAY be subject to limits
      imposed by the server. When requesting a renewal, **the only supported unit is ``y`` (standing for a year). The number of units available can be ranging from ``1`` to ``10`` years, depending on the current expiry date of a domain and specific settings which are applying to given registrar
* a ``<domain:authInfo>`` element that contains authorization
      information associated with the domain object or authorization
      information associated with the domain object's registrant or
      associated contacts.


**Points of Interest**:
* if providing ``<domain:authInfo>``. there is no support currently for specifying ``roid`` attribute of registrant or related contacts - it will be ignored if given. If ``authInfo`` is provided, it **needs to be the ``authInfo`` of the domain**.
* as stated above, when requesting a transfer of a domain, registrar can optionally request an extension of the registration term for given domain. What is important to have in mind, is that this information is subject to ``tld`` specific settings, thus:
   * it can be omitted and it this case the default length of extension for given zone will apply
   * if given value for extension period is less then the default value for given zone (i.e. registrar is requesting for an extension of 1 year, but all domains getting transferred in give zone are getting extended by 2 years), then the zone settings will apply.
   * if given value for extension is greater than the value specified at the zone level, this is for how long the domain will get extended.

* length of the extension of registration period when domains are getting transferred is being specified by the owner of given ``tld`` and can differ from one zone to the other.

* if the requesting client has specified invalid ``<domain:authInfo>`` details (or didn't give those at all), there are two possible outcomes:
    * if the registrar who owns that domain has requested that transfers without an ``authInfo`` (or with invalid details) should be rejected, request will fail with **``2202``** (**``authorization error``**)
    * if that registrar is allowing requests without invalid / missing ``authInfo``, it will create a pending transfer, which will need to be explicitly approved or rejected by the owning client. 

### Response Structure
As stated in the RFC:

```
When a <transfer> command has been processed successfully, the EPP
   <resData> element MUST contain a child <domain:trnData> element that
   identifies the domain namespace.  The <domain:trnData> element
   contains the same child elements defined for a transfer query
   response.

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
**Please note**: processing of ``<domain:transfer>`` requests with ``op`` attribute equal to ``request`` is dependent on whether the client who is sending the request has provided the auth info for given domain.


**requesting domain transfer without providing an ``authInfo`` details:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/request/request_without_authorization_without_extension.xml)

    In this case we are sending ``<domain:transfer>`` for a domain, without giving ``authInfo`` details for it.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/request/request_without_authorization_without_extension_response.xml)

    After successfully processing the request, server will respond with a response containing response code **``1001``** (**``Command completed successfully; action pending``**). Everything was processed successfully and transfer request is pending action from the registrar owning the domain.

**requesting domain transfer and providing a valid ``authInfo`` for given domain:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/request/request_with_authorization_without_extension.xml)

    In this case we are sending ``<domain:transfer>`` for a domain. Lets assume, that we are providing a valid ``authInfo`` details.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/request/request_with_authorization_without_extension_response.xml)

    After successfully processing the request, server will respond with a response containing response code ``1000``, and stating that given transfer request has been processed and because ``authInfo`` was correct, server has automatically approved the request, finalising the transfer of given domain. (which can be seen in ``<domain:trStatus>serverApproved</domain:trStatus>`` node).
 
**requesting domain transfer while domain is already pending transfer**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/request/request_without_authorization_without_extension.xml)

    In this case we are sending ``<domain:transfer>`` request for a domain, not knowing that given domain is already pending acceptation of another transfer request.


* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/request/request_without_authorization_without_extension_pending_transfer_response.xml)

    Server responds with error code **``2300``** (**``object pending transfer``**).



**requesting domain transfer and asking for yearly renewal of a domain:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/request/request_without_authorization_with_1_yr_extension.xml)

    In this case we are sending ``<domain:transfer>`` for a domain and asking to additionally renew it for 1 year. It's not visible in the request, but the requested domain has an expiry date of **2014-08-16**

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/request/request_without_authorization_with_1_yr_extension_response.xml)

    After successfully processing the request, server will respond with a response containing response code **``1001``** (**``Command completed successfully; action pending``**), and stating that given transfer request has been processed, but the result is pending. Also, as you can see, the expiry date reported back by the server has been increased by one year (it's equal to **2015-08-16**). This means, that if the transfer request will be approved by the currently owning client, domain will be extended by one year.

**requesting domain transfer and asking for yearly renewal of a domain when zone is configured to minimum extend by 2 years on transfers:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/request/request_without_authorization_with_1_yr_extension.xml)

    In this case we are sending ``<domain:transfer>`` for a domain and asking to additionally renew it for 1 year. It's not visible in the request, but the requested domain has an expiry date of **2014-08-16**

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/request/request_without_authorization_with_1_yr_extension_with_2_year_zone_response.xml)

    After successfully processing the request, server will respond with a response containing response code **``1001``** (**``Command completed successfully; action pending``**), and stating that given transfer request has been processed, but the result is pending. 

    **Please note**: Even though the domain was requested to be extended by 1 year, you can see that the expiry date in the response is set to **2016-08-16**. This had happened because the settings for given zone (as specified by the policy of zone owner) are enforcing two yearly renewals on transfers.

===

### Examples of invalid requests

**invalid: unsupported zone or non-existing domain:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/request/invalid_request_for_unsupported_zone.xml)

    In this case we are sending ``<domain:transfer>`` request for a domain which doesn't exist in the registry.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/request/invalid_request_for_unsupported_zone_response.xml)

    Server is responding with error **``2303``** (**``object does not exist``**)

**invalid: unsupported period extension unit:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/request/invalid_request_unsupported_period_extension_unit.xml)

    In this case we are sending ``<domain:transfer>`` request for a domain and asking for an extension of one year. 

    **Error**: specified unit (``year``) is invalid - the only supported one is ``y`` (standing for a year)

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/request/invalid_request_unsupported_period_extension_unit_response.xml)

    Server is responding with error **``2004``** (**``parameter value range error``**)

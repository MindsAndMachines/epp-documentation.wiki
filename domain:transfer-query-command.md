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
      information associated with the domain object.

**Points of Interest**:
* difference from RFC: if providing ``<domain:authInfo>`` there is no support currently for specifying ``roid`` attribute of registrant or related contacts - it will be ignored if given. If ``authInfo`` is provided, it **needs to be the ``authInfo`` of the domain**.

* if the requesting client has specified invalid ``<domain:authInfo>`` details, there are two possible outcomes:
    * if the registrar who owns that domain has requested that transfers without an ``authInfo`` (or with invalid details) should be rejected, request will fail with **``2202``** (**``authorization error``**)
    * if that registrar is allowing requests without invalid / missing ``authInfo``, it will return basic information about the latest domain transfer. 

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
**Please note**: processing of ``<domain:transfer>`` requests with ``op`` attribute equal to ``query`` is dependent on whether the client who is sending the request has provided the auth info for given domain **AND** if he had created the latest transfer request.

**query without authorization details, when registrar rejects all requests without authorization or when the query was sent not by the client who created latest transfer request**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/query/query_without_authorization.xml)

    In this case we are sending ``<domain:transfer>`` query command without authorization details.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/query/query_without_authorization_response.xml)

    The response in here is dependant on:
        * If registrar owning the domain is automatically rejecting any transfer requests without authorization details, server will respond with the response seen above: **``2202``** (**``authorization error``**)
        * if registrar who is sending the query is not the one who had created the latest transfer request, server will respond with the response seen above: **``2202``** (**``authorization error``**)
        * if registrar who is sending the query is the one who had created the latest transfer request, results can be seen in the next example.

**query with valid authorization details:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/query/query_with_authorization.xml)

    In this case we are sending ``<domain:transfer>`` query command with valid authorization details.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/query/query_with_authorization_response.xml)

    If request was sent from registrar who created the transfer request, he will receive a response with result code of ``1000`` and the current status of the pending transfer request.

    **Please note:** if request sent from a registrar who is neither the sponsoring client of a domain nor the client who issued latest transfer request, even if he will submit valid ``authInfo`` details, he will be rejected the access to view the status of the transfer request (**``2202``** (**``authorization error``**) )

**query about nonexistant object:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/query/query_nonexisting_object.xml)

    In this case we are sending ``<domain:transfer>`` query command to ask about nonexistant object (but the same result will be given if the the ``tld`` of the object is not existing

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/query/query_nonexisting_object_response.xml)

    Server is responding with error **``2303``** (**``object does not exist``**)

**query when no transfer request has been made:**

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/query/query_no_transfer_request_made.xml)

    In this case we are sending ``<domain:transfer>`` query command to ask about status of the transfer request when no transfer request is pending

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/query/query_no_transfer_request_made_response.xml)

    Server is responding with error **``2301``** (**``object not pending transfer``**)


===

### Examples of invalid requests

**invalid operation specified:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/query/invalid_query_operation.xml)

    In this case we are sending ``<domain:transfer>`` command with invalid operation specified.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/query/invalid_query_operation_response.xml)

    Server is responding with error **``2004``** (**``parameter value range error``**)



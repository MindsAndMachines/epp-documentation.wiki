``<domain:transfer>`` provides an ``approve`` operation which allows to approve pending transfer request by the registrar who owns the domain. Command has been implemented based on the [RFC 5730, section 2.9.3.4](http://tools.ietf.org/html/rfc5730#section-2.9.3.4) and [RFC 5731, section 3.2.4](http://tools.ietf.org/html/rfc5731#section-3.2.4)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/domain/transfer/approve).

===

Quoting, the previously mentioned RFC:

```
   Once a transfer request has been received by the server, the server
   MUST notify the current sponsoring client of the requested transfer
   either by queuing a service message for retrieval via the <poll>
   command or by using an out-of-band mechanism to inform the client of
   the request.  The current status of a pending <transfer> command for
   any object can be found using the <transfer> query command.  Transfer
   service messages MUST include the object-specific elements specified
   for <transfer> command responses.

   The current sponsoring client MAY explicitly approve or reject the
   transfer request.  The client can approve the request using a
   <transfer> command with the value of the "op" attribute set to
   "approve".  The client can reject the request using a <transfer>
   command with the value of the "op" attribute set to "reject".
```

### Request Structure
In addition to the standard EPP elements, ``<transfer>`` commands with an ``op`` of ``approve`` MUST have:

* a ``<domain:name>`` element that contains the fully qualified name of the domain object to be queried.
* a``<domain:authInfo>`` element that contains authorization
      information associated with the domain object.

**Points of Interest**:
* if providing ``<domain:authInfo>`` and specifying ``roid`` attribute, please make sure that this will be the authInfo of domain registrant.

* if the requesting client has specified invalid ``<domain:authInfo>`` details, there are two possible outcomes:
    * if the registrar who owns that domain has requested that transfers without an ``authInfo`` (or with invalid details) should be rejected, request will fail with **``2202``** (**``authorization error``**)
    * if that registrar is allowing requests without invalid or with missing ``authInfo``, it will return basic information about the latest domain transfer.

### Response Structure
As stated in the RFC:

```
When a <transfer> command has been processed successfully, a server
   MUST respond with an EPP <resData> element that MUST contain a child
   element that identifies the object namespace.  The child elements of
   the <resData> element are object-specific, but they MUST include
   elements that identify the object, the status of the transfer, the
   identifier of the client that requested the transfer, the date and
   time that the request was made, the identifier of the client that is
   authorized to act on the request, the date and time by which an
   action is expected, and an OPTIONAL date and time noting changes in
   the object's validity period (if applicable) that occur as a result
   of the transfer.

   (...)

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

**approval of pending domain transfer**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/approve/approve_pending_request.xml)

    In this case we are sending ``<domain:transfer>`` approve command to approve a pending tranfer request.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/approve/approve_pending_request_response.xml)

    Command has been processed successfully - server has returned result code ``1000``, along with all relevant information about given transfer request. Given domain, along with all subordinate hosts has been transferred to the client who origially had issued the transfer request.

**approval of already finalised transfer request**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/approve/approve_already_finalised_request.xml)

    In this case we are sending ``<domain:transfer>`` approve command to approve a transfer request, which was already finalised. 

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/approve/approve_already_finalised_request_response.xml)

    Server is responding with error result code - **``2002``** (**``command use error``**) - as the transfer isn't pending, so it can't be approved.

**approval of non-existing transfer request**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/approve/approve_nonexisting_transfer_request.xml)

    In this case we are sending ``<domain:transfer>`` approve command to approve a transfer request, but the domain doesn't have any

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/approve/approve_nonexisting_transfer_request_response.xml)

    Server is responding with error result code - **``2301``** (**``object not pending transfer``**)



### Examples of invalid requests

**approval of transfer request for nonexisting domain**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/approve/approve_nonexisting_domain.xml)

    In this case we are sending ``<domain:transfer>`` approve command to approve a transfer request for a domain which doesn't exist.
* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/approve/approve_nonexisting_domain_response.xml)

    Server is responding with error result code - **``2303``** (**``object does not exist``**).




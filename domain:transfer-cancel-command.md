``<domain:transfer>`` provides a ``cancel`` operation which allows to cancel pending transfer request by the registrar who created that pull request originally. Command has been implemented based on the [RFC 5730, section 2.9.3.4](http://tools.ietf.org/html/rfc5730#section-2.9.3.4)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/domain/transfer/cancel).

===

Quoting, the previously mentioned RFC:

```
A client who wishes to assume sponsorship of a known object from
   another client uses the <transfer> command with the value of the "op"
   attribute set to "request".  Once a transfer has been requested, the
   same client can cancel the request using a <transfer> command with
   the value of the "op" attribute set to "cancel".  A request to cancel
   the transfer MUST be sent to the server before the current sponsoring
   client either approves or rejects the transfer request and before the
   server automatically processes the request due to responding client
   inactivity.
```

### Request Structure
In addition to the standard EPP elements, ``<transfer>`` commands with an ``op`` of ``cancel`` MUST have:

* a ``<domain:name>`` element that contains the fully qualified name of the domain object to be queried.
* an OPTIONAL ``<domain:authInfo>`` element that contains authorization
      information associated with the domain object.

**Points of Interest**:
* **difference from RFC 5730**: if providing ``<domain:authInfo>`` there is no support currently for specifying ``roid`` attribute of registrant or related contacts - it will be ignored if given. If ``authInfo`` is provided, it **needs to be the ``authInfo`` of the domain**.

* if the requesting client has specified invalid ``<domain:authInfo>`` details, there are two possible outcomes:
    * if the registrar who owns that domain has requested that transfers without an ``authInfo`` (or with invalid details) should be rejected, request will fail with **``2202``** (**``authorization error``**)
    * if that registrar is allowing requests without invalid / missing ``authInfo``, it will return basic information about the latest domain transfer.


### Response Structure
As stated in the RFC:

```
When a <transfer> cancellation command has been processed successfully, the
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
**Please note**: processing of ``<domain:transfer>`` requests with ``op`` attribute equal to ``cancel`` is only allowed to the clients who had originally issued those requests.

**cancellation request for a pending domain transfer**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/cancel/cancel_pending_request.xml)

    In this case we are sending ``<domain:transfer>`` cancel command for a request which is pending.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/cancel/cancel_pending_request_response.xml)

    Command has been processed successfully - server has returned result code ``1000``, along with all relevant information about given transfer request

**cancellation request from a different client, than the one origianlly issuing it**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/cancel/cancel_pending_request.xml)

    In this case we are sending ``<domain:transfer>`` cancel command for a request which is pending. It's not visible in this request, so lets assume that the client who has send it, is not the client who had originally requested that domain transfer.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/cancel/cancel_pending_request_by_different_client_response.xml)

    Server is rejecting that cancellation request as it's not coming from the client who had originally created it. The result code is equal to **``2202``** (**``invalid authorization information``**)

**cancellation request for a nonexisting transfer request**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/cancel/cancel_nonexistant_transfer_request.xml)

    In this case we are sending ``<domain:transfer>`` cancel command, but the domain does not have any pending transfer requests.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/cancel/cancel_nonexistant_transfer_request_response.xml)

    Server is responding with error **``2301``** (**``object not pending transfer``**)

**cancellation request for a ``<domain:tranfer>`` which is already finalised**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/cancel/cancel_for_finalised_request.xml)

    In this case we are sending ``<domain:transfer>`` cancel command, but the domain has been already transferred.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/transfer/cancel/cancel_for_finalised_request_response.xml)

    Server is responding with error **``2002``** (**``command use error``**)

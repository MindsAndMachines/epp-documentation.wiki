``<contact:transfer>`` query command has **NOT** been implemented. Regardless, the following is a description of the command based on the [RFC 5733, section 3.1.3](http://tools.ietf.org/search/rfc5733#section-3.1.3)

Since contact transfer is **NOT** supported, the sample requests and responses provided [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/contact/) are purely based on the previously mentioned [RFC](http://tools.ietf.org/search/rfc5733#section-3.1.3).

===

Quoting, the previously mentioned RFC:
```
The EPP <transfer> command provides a query operation that allows a
   client to determine the real-time status of pending and completed
   transfer requests.  In addition to the standard EPP command elements,
   the <transfer> command MUST contain an "op" attribute with value
   "query", and a <contact:transfer> element that identifies the contact
   namespace.
```

Please note that this command provides just a ***hint***. Due to the nature of how EPP operates, it might be possible that from the time of running ``<contact:transfer>`` command to the time of running ``<contact:create>``, somebody else might already create the id, in which case the ``<create>`` command will fail with appropriate error message, stating that the id is already taken.


### Request Structure
In addition to the standard EPP elements, ``<transfer>`` command must have:
* a ``<contact:id>`` element that contains the server-unique identifier
      of the contact object to be queried.

There is also an **OPTIONAL** ``<contact:authInfo>`` element, which as stated in the RFC:
```
   -  An OPTIONAL <contact:authInfo> element that contains authorization
      information associated with the contact object.  If this element
      is not provided or if the authorization information is invalid,
      server policy determines if the command is rejected or if response
      information will be returned to the client.
```


### Response Structure
As stated in the RFC:

```
   When a <transfer> query command has been processed successfully, the
   EPP <resData> element MUST contain a child <contact:trnData> element
   that identifies the contact namespace.  The <contact:trnData> element
   contains the following child elements:

   -  A <contact:id> element that contains the server-unique identifier
      for the queried contact.

   -  A <contact:trStatus> element that contains the state of the most
      recent transfer request.

   -  A <contact:reID> element that contains the identifier of the
      client that requested the object transfer.

   -  A <contact:reDate> element that contains the date and time that
      the transfer was requested.

   -  A <contact:acID> element that contains the identifier of the
      client that SHOULD act upon a PENDING transfer request.  For all
      other status types, the value identifies the client that took the
      indicated action.

   -  A <contact:acDate> element that contains the date and time of a
      required or completed response.  For a pending request, the value
      identifies the date and time by which a response is required
      before an automated response action SHOULD be taken by the server.
      For all other status types, the value identifies the date and time
      when the request was completed.
```

===

### Example of a valid request

**Requesting transfer from an existing contact:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_query_transfer.xml)

    In this case we are asking to ``<transfer>`` a contact with id ``contact_id`` so that it's information can be viewed.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_query_transfer_response.xml)

    The response will contain a result code of ``1000``, in addition to a ``<resData>`` node:
```
                <resData>
                  <contact:trnData
                       xmlns:contact="urn:ietf:params:xml:ns:contact-1.0">
                        <contact:id>contact_id</contact:id>
                        <contact:trStatus>pending</contact:trStatus>
                        <contact:reID>ClientX</contact:reID>
                        <contact:reDate>2000-06-06T22:00:00.0Z</contact:reDate>
                        <contact:acID>ClientY</contact:acID>
                        <contact:acDate>2000-06-11T22:00:00.0Z</contact:acDate>
                      </contact:trnData>
                </resData>  
```

===

### Example of a request on our system, which does **NOT** support contact transfer query requests:

**Requesting transfer query for a contact on a system that does NOT support them:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_query_transfer.xml)

    In this case we are asking to query a ``<transfer>`` a contact with id ``contact_id``.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_request_transfer_not_supported_response.xml)

    After processing the request, server will respond with a response containing response code ``2102`` and a an appropriate message with the <result> node: 
    
```    
        <result code='2102'>
            <msg>Unimplemented option</msg>
        </result>
```
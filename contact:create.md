The ``<contact:create>`` transform command has been implemented based on the [RFC 5733, section 3.2.1](http://tools.ietf.org/search/rfc5733#section-3.2.1).

Contact create requests and responses can be referenced [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/contact/).

===

Quoting, the previously mentioned RFC:
```
The EPP <create> command provides a transform operation that allows a
   client to create a contact object.  In addition to the standard EPP
   command elements, the <create> command MUST contain a <contact:
   create> element that identifies the contact namespace.
```

Please note that this command provides just a ***hint***. Due to the nature of how EPP operates, it might be possible that from the time of running ``<contact:create>`` command to the time of running ``<contact:create>``, somebody else might already create the id, in which case the ``<create>`` command will fail with appropriate error message, stating that the id is already taken.


### Request Structure
In addition to the standard EPP elements, ``<create>`` command must have:
```
   -  A <contact:id> element that contains the desired server-unique
      identifier for the contact to be created.

   -  One or two <contact:postalInfo> elements that contain postal-
      address information.  Two elements are provided so that address
      information can be provided in both internationalized and
      localized forms; a "type" attribute is used to identify the two
      forms.  If an internationalized form (type="int") is provided,
      element content MUST be represented in a subset of UTF-8 that can
      be represented in the 7-bit US-ASCII character set.  If a
      localized form (type="loc") is provided, element content MAY be
      represented in unrestricted UTF-8.  The <contact:postalInfo>
      element contains the following child elements:

      o  A <contact:name> element that contains the name of the
         individual or role represented by the contact.

      o  A <contact:addr> element that contains address information
         associated with the contact.  A <contact:addr> element contains
         the following child elements:
         *  A <contact:city> element that contains the contact's city.
         *  A <contact:cc> element that contains the contact's country
            code.

   -  A <contact:email> element that contains the contact's email
      address.

   -  A <contact:authInfo> element that contains authorization
      information to be associated with the contact object.  This
      mapping includes a password-based authentication mechanism, but
      the schema allows new mechanisms to be defined in new schemas.
```

There are also some **OPTIONAL** ``<contact:transfer>`` elements that can be included, which as stated in the RFC:

```
   -  An OPTIONAL <contact:org> element that contains the name of the
         organization with which the contact is affiliated.

   -  An OPTIONAL <contact:sp> element that contains the contact's
            state or province.

   -  An OPTIONAL <contact:pc> element that contains the contact's
            postal code.

   -  An OPTIONAL <contact:voice> element that contains the contact's
      voice telephone number.

   -  An OPTIONAL <contact:fax> element that contains the contact's
      facsimile telephone number.

   -  An OPTIONAL <contact:disclose> element that allows a client to
      identify elements that require exceptional server-operator
      handling to allow or restrict disclosure to third parties.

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

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_request_transfer.xml)

    In this case we are asking to ``<transfer>`` a contact with id ``contact_id`` so that it's information can be viewed.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_request_transfer_response.xml)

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

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_request_transfer.xml)

    In this case we are asking to query a ``<transfer>`` a contact with id ``contact_id``.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_request_transfer_not_supported_response.xml)

    After processing the request, server will respond with a response containing response code ``2102`` and a an appropriate message with the <result> node: 
    
```    
        <result code='2102'>
            <msg>Unimplemented option</msg>
        </result>
```
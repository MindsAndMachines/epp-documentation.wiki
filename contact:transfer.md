The ``<contact:transfer>`` transform command has not been implemented on our system, and as such is **NOT SUPPORTED**. However, we have still provided it's description below, based on the [RFC 5733, section 3.2.4](http://tools.ietf.org/search/rfc5733#section-3.2.4).

Contact transfer requests and the response you will receive from our system can be referenced [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/contact/).

===

Quoting, the previously mentioned RFC:
```
   The EPP <transfer> command provides a transform operation that allows
   a client to manage requests to transfer the sponsorship of a contact
   object.  In addition to the standard EPP command elements, the
   <transfer> command MUST contain a <contact:transfer> element that
   identifies the contact namespace.
```

Please note that this command provides just a ***hint***. Due to the nature of how EPP operates, it might be possible that from the time of writing ``<contact:transfer>`` command to the time of running ``<contact:transfer>`` request, somebody else might already deleted the contact id, in which case the ``<transfer>`` command will fail with an appropriate error message, stating that the id does not exist.


### Request Structure
In addition to the standard EPP elements, ``<transfer>`` command must have:
```
   -  A <contact:id> element that contains the server-unique identifier
      of the contact object for which a transfer request is to be
      created, approved, rejected, or cancelled.

   -  A <contact:authInfo> element that contains authorization
      information associated with the contact object.
```

Every EPP <transfer> command MUST contain an "op" attribute that identifies the transfer operation to be performed.

### Response Structure
As stated in the RFC:

```
   When a <transfer> command has been processed successfully, the EPP
   <resData> element MUST contain a child <contact:trnData> element that
   identifies the contact namespace.  The <contact:trnData> element
   contains the same child elements defined for a <transfer> query
   response.
```

===

### Example of a contact transfer request

**Contact transfer request to transfer an existing contact id:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_transfer.xml)

    In this case we are requesting to ``<transfer>`` a contact with id ``contact_id``.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_delete_response.xml)

    Since our system does **NOT SUPPORT** this option, the response will contain a result code of ``2102`` within the ``<result>`` node and will display an appropriate message:
```
        <result code='2102'>
            <msg>Unimplemented option</msg>
        </result>
```
 
===

### Examples of an invalid contact delete request:

**Requesting to perform a contact delete for a contact id that does not exist:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_delete_unkown.xml)

    In this case we are asking to create a ``<contact>`` but with the required parameter contact id missing.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_delete_unkown_response.xml)

    After processing the request, server will respond with a response code ``2303`` and a an appropriate message with the <result> node: 
    
```    
        <result code='2303'>
            <msg>Object does not exist</msg>
        </result>
```

**Requesting to perform a contact delete query for a contact id that is associated with an active domain:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_delete_association.xml)

    In this case we are asking to delete a ``<contact>`` that is associated with an active domain.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_delete_association_response.xml)

    After processing the request, server will respond with a response code ``2305`` and an appropriate message with the <result> node: 
    
```    
        <result code='2305'>
            <msg>Object association prohibits operation</msg>
        </result>
```
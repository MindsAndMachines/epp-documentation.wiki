``<contact:delete>`` request has been implemented based on the [RFC 5733, section 3.2.2](http://tools.ietf.org/search/rfc5733#section-3.2.2).

Contact create requests and responses can be referenced [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/contact/).

===

Quoting, the previously mentioned RFC:
```
   The EPP <delete> command provides a transform operation that allows a
   client to delete a contact object.  In addition to the standard EPP
   command elements, the <delete> command MUST contain a <contact:
   delete> element that identifies the contact namespace. 
```

Due to the nature of how EPP operates, it might be possible that from the time of writing a ``<contact:delete>`` command to the time of running ``<contact:delete>``, somebody else might already deleted the ``<contact:id>``, in which case the ``<contact:delete>`` command will fail with appropriate error message, stating that the id does not exist.


### Request Structure
In addition to the standard EPP elements, a ``<contact:delete>`` command must have:
```
   -  A <contact:id> element that contains the desired server-unique
      identifier for the contact to be created.
```
Some important constraints to the ``<contact:delete>`` element, as outlined in the RFC, are:

```
   -  A contact object SHOULD NOT be deleted if it is associated with other known objects.
  
   -  An associated contact SHOULD NOT be deleted until associations with other known objects have been broken.

   -  A server SHOULD notify clients that object relationships exist by sending a 2305 error response code when a <delete> command is attempted and fails due to existing object relationships.
```

### Response Structure
As stated in the RFC:

```
   When a <delete> command has been processed successfully, a server
   MUST respond with an EPP response with no <resData> element.  
```

===

### Example of a valid ``<contact:delete>`` request

**Valid ``<contact:delete>`` request:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_delete.xml)

    In this case we are asking to ``<contact:delete>`` a contact with ``<contact:id>`` ``contact_id`` so that the ``<contact:id>`` can be removed.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_delete_response.xml)

    The response will contain a result code of ``1000`` within the ``<result>`` node and will display an appropriate message:
```
    <result code='1000'>
      <msg>Command completed successfully</msg>
    </result>
```
 
===

### Examples of an invalid ``<contact:delete>`` request:

**Requesting to delete a contact that does not exist:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_delete_unkown.xml)

    In this case we are asking to ``<contact:delete>`` a ``<contact:id>`` but with the required parameter ``<contact:id>`` missing.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_delete_unkown_response.xml)

    After processing the request, the server will respond with a response code ``2303`` and an appropriate message with the <result> node: 
    
```    
        <result code='2303'>
            <msg>Object does not exist</msg>
        </result>
```

**Requesting to delete a contact associated with an active domain:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_delete_association.xml)

    In this case we are asking to ``<contact:delete>`` a ``<contact:id>`` ``contact_associated_id`` that is associated with an active domain.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_delete_association_response.xml)

    After processing the request, server will respond with a response code ``2305`` and an appropriate message with the <result> node: 
    
```    
        <result code='2305'>
            <msg>Object association prohibits operation</msg>
        </result>
```
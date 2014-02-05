The ``<contact:update>`` transform command has been implemented based on the [RFC 5733, section 3.2.5](http://tools.ietf.org/search/rfc5733#section-3.2.5).

Contact update requests and responses can be referenced [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/contact/).

===

Quoting, the previously mentioned RFC:
```
   The EPP <update> command provides a transform operation that allows a
   client to modify the attributes of a contact object.  In addition to
   the standard EPP command elements, the <update> command MUST contain
   a <contact:update> element that identifies the contact namespace.
```

Please note that this command provides just a ***hint***. Due to the nature of how EPP operates, it might be possible that from the time of writing ``<contact:update>`` command to the time of running ``<contact:update>``, somebody else might have already deleted the contact id, in which case the ``<update>`` command will fail with appropriate error message, stating that the id does not exist.


### Request Structure
In addition to the standard EPP elements, ``<update>`` command must have:
```
   -  A <contact:id> element that contains the server-unique identifier
      of the contact object to be updated.
```
The user **must** also specify one of the following **OPTIONAL** elements if it **is not being extended**:
```
   -  An OPTIONAL <contact:add> element that contains attribute values
      to be added to the object.

   -  An OPTIONAL <contact:rem> element that contains attribute values
      to be removed from the object.

   -  An OPTIONAL <contact:chg> element that contains object attribute
      values to be changed.
```
All of the above elements MAY be omitted if an <update> extension is present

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

### Example of a valid contact delete request

**Valid contact delete request to remove a new contact id:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_delete.xml)

    In this case we are asking to ``<delete>`` a contact with id ``contact_id`` so that the contact id can be removed.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_delete_response.xml)

    The response will contain a result code of ``1000`` within the ``<result>`` node and will display an appropriate message:
```
    <result code='1000'>
      <msg>Command completed successfully</msg>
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
``<host:delete>`` transformation command has been implemented based on [RFC 5732, Section 3.2.2](http://tools.ietf.org/html/rfc5732#section-3.2.2)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository ](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/host/delete).

===

Quoting the previously mentioned RFC:

```
The EPP <delete> command provides a transform operation that allows a client to delete a host object.

...

The EPP <delete> command provides a transform operation that allows a
client to delete a host object.  In addition to the standard EPP
command elements, the <delete> command MUST contain a <host:delete>
element that identifies the host namespace.
 
The <host:delete> element contains the following child elements - A 
<host:name> element that contains the fully qualified name of the 
host object to be deleted.

```   

The following stipulations should be noted to ensure correct use -
* A host name object SHOULD NOT be deleted if the host object is associated with 
any other object. For example, if the host object is associated with a domain object, 
the host object SHOULD NOT be deleted until the existing association has been broken.
* Deleting a host object without first breaking existing associations can cause
DNS resolution failure for domain objects that refer to the deleted host object.


### Request Structure

The ``<delete>`` MUST contain a ``<host:delete>`` element that identifies the host namespace, which contains:

* 1 or more ``<host:name>`` elements containing the fully qualified name of the host object to be deleted.

### Response Structure

When a ``<delete>`` command has been processed successfully, the EPP ``<resData>`` element MUST NOT be returned in the response. The following should be returned -  

* A ``<result code=1000>`` confirmation of successful deletion
* A ``<msg> Command completed successfully</msg>``

### Examples of valid requests

**Valid host delete request - No links/associations**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/delete/delete_request_valid.xml)

Here we ``<delete>`` a host by providing a ``<host:name>`` to be deleted

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/delete/delete_response_valid.xml)

he response will contain a result code of ``1000`` within the ``<result>`` node and will display an appropriate message:
```
    <result code='1000'>
      <msg>Command completed successfully</msg>
    </result>
```
 

### Examples of invalid requests


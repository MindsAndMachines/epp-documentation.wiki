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

**Valid host delete**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/delete/delete_request_valid.xml)

The ``<delete>`` command is used by providing an existing host name within the ``<host:name>`` node

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/delete/delete_response_valid.xml)

The response will contain a result code of ``1000`` within the ``<result>`` node and will display an appropriate message:
```
    <result code='1000'>
      <msg>Command completed successfully</msg>
    </result>
```
 

### Examples of invalid requests

**Attempting to delete a host that does not exist**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/delete/delete_request_nohostexists.xml)

An attempt to ``<delete>`` a host that is not present on the server, an invalid ``<host:name>`` value will be provided.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/delete/delete_response_nohostexists.xml)

The response will contain a result code of ``2303`` within the ``<result>`` node and will display an appropriate message:
```
    <result code='2303'>
      <msg>Object does not exist</msg>
    </result>
```

**Providing a blank host name**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/delete/delete_request_blank.xml)

A blank ``<host:name>`` value is provided.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/delete/delete_response_blank.xml)

The response will contain a result code of ``2400`` within the ``<result>`` node and will display an appropriate message:
```
    <result code='2400'>
      <msg>Command Failed</msg>
    </result>
```

**Attempting to delete host linked objects**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/delete/delete_request_linkedobject.xml)

A host name with any amount of associated linked objects is provided through the ``<host:name>`` command. Hosts with associated values MAY NOT be deleted.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/delete/delete_response_linkedobject.xml)

The response will contain a result code of ``2400`` within the ``<result>`` node and will display an appropriate message:
```
    <result code='2305'>
      <msg>Object association prohibits operatio</msg>
    </result>
```

**Providing an incorrect EPP request**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/delete/delete_request_parametermissing.xml)

Two epp ``<command>`` sections are provided. 

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/delete/delete_response_parametermissing.xml)

The response will contain a result code of ``2003`` within the ``<result>`` node and will display an appropriate message:
```
    <result code='2305'>
      <msg>Required parameter missing</msg>
    </result>
```

**Attempting to delete a host which has a host status value of clientDeleteProhibited**

Three EPP requests must be submitted to verify this feature. The user needs to be logged in as a basic user, admin users privileges will supercede the clientDeleteProhibited status value and cause the EPP request to successfully delete the host.

-Request1 - CREATE a new host
-Request2 - UPDATE the host status value using ``<host:status s="clientDeleteProhibited"/>``
-Request3 - attempt to DELETE the host.

* [request1](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/delete/delete_deleteprohibited_request1.xml)
* [request2](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/delete/delete_deleteprohibited_request2.xml)
* [request3](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/delete/delete_deleteprohibited_request3.xml)

A host is created and updated to include ``<host:status s="clientDeleteProhibited"/>``, this will result in the server rejecting attempts to delete the host. 

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/delete/delete_deleteprohibited_response.xml)

The response will contain a result code of ``2304`` within the ``<result>`` node and will display an appropriate message:
```
    <result code='2304'>
      <msg>Object status prohibits operation</msg>
    </result>
```


``<host:delete>`` transformation command has been implemented based on [RFC 5732, Section 3.2.2](http://tools.ietf.org/html/rfc5732#section-3.2.2)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository ](https://github.com/Mi ndsAndMachines/epp-documentation/tree/master/src/epp/host/delete).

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

* A ``<host:name>`` element that contains the fully qualified name of the host object to be created.
* Zero or more ``<host:addr>`` elements that contain the IP addresses to be associated with the host. The default IP address format will be IPv4, unless otherwise stated in the ``ip`` attribute:
    * ``<host:addr>``: Will expect the IP address to be in IPv4 format.
         * ``<host:addr>192.0.2.2</host:addr>``
    * ``<host:addr ip="v4">``: Will expect the IP address to be in IPv4 format.
         * ``<host:addr ip="v4">192.0.2.29</host:addr>``
    * ``<host:addr ip="v6">``: Will expect the IP address to be in IPv6 format.
         * ``<host:addr ip="v6">1080:0:0:0:8:800:200C:417A</host:addr>``

### Response Structure

When a ``<create>`` command has been processed successfully, the EPP ``<resData>`` element MUST contain a child ``<host:creData>`` element that identifies the host namespace and contains:

* A ``<host:name>`` containing the fully qualified name of the host object.
* A ``<host:crDate>`` containing the date and time of host-object creation.

### Examples of valid requests

### Examples of invalid requests


### Relationship of Domain Objects and Host Objects

### Domain and Host names

### Contact and Client Identifiers

### Status Values

Taken from [RFC 5731, Section 2.3](http://tools.ietf.org/html/rfc5731#section-2.3)

```
A domain object MUST always have at least one associated status
value.  Status values can be set only by the client that sponsors 
domain object and by the server on which the object resides.  A
client can change the status of a domain object using the EPP
<update> command.  Each status value MAY be accompanied by a string
of human-readable text that describes the rationale for the status
applied to the object.

A client MUST NOT alter status values set by the server.  A server
MAY alter or override status values set by a client, subject to local
server policies.  The status of an object MAY change as a result of
either a client-initiated transform command or an action performed by
a server operator.

Status values that can be added or removed by a client are prefixed
with "client".  Corresponding status values that can be added or
removed by a server are prefixed with "server".  Status values that
do not begin with either "client" or "server" are server-managed.
```

Possible status value descriptions:

* ``clientDeleteProhibited``, ``serverDeleteProhibited``
    Requests to delete the object MUST be rejected, none of these status can be combined with ``pendingDelete`` status.
* ``clientHold``, ``serverHold``
    DNS delegation information MUST NOT be published for the object.
* ``clientRenewProhibited``, serverRenewProhibited
    Requests to renew the object MUST be rejected, none of these status can be combined with ``pendingRenew`` status.
* ``clientTransferProhibited``, ``serverTransferProhibited``
    Requests to transfer the object MUST be rejected, none of these status can be combined with ``pendingTransfer`` status.
* ``clientUpdateProhibited``, ``serverUpdateProhibited``
    Requests to update the object (other than to remove this status) MUST be rejected, none of these status can be combined with ``pendingUpdate`` status.
* ``inactive``
    Delegation information has not been associated with the object. This is the default status when a domain object is first created and there are no associated host objects for the DNS delegation. This status can also be set by the server when all host-object associations are removed.
* ``ok``
    This is the normal status value for an object that has no pending operations or prohibitions. This status must not be combined with any other status.
* ``pendingCreate``, ``pendingUpdate``, ``pendingDelete``, ``pendingRenew``, ``pendingUpdate``
    A transform command has been processed for the object, but the action has not been completed by the server. Server operators can delay action completion for a variety of reasons, such as to allow for human review or third-party action. A transform command that is processed, but whose requested action is pending, is noted with response code 1001. NONE of these status may enabled together.

    When the requested action has been completed, the pendingCreate, pendingDelete, pendingRenew, pendingTransfer, or pendingUpdate status value MUST be removed, and the clients involved in the transaction MUST be notified.

Status combination restrictions:

* ``ok`` status MUST NOT be combined with any other status
* ``pendingDelete`` status MUST NOT be combined with either ``clientDeleteProhibited`` or ``serverDeleteProhibited``
* ``pendingRenew`` status MUST NOT be combined with either ``clientRenewProhibited`` or ``serverRenewProhibited``

### Dates and Times

Date and time attribute values MUST be represented in UTC using the Gregorian Calendar. The extended date-time form using upper case "T" and "Z" characters defined in [W3C.REC-xmlschema-2-20041028](http://www.w3.org/TR/xmlschema-2/#formatdetails) MUST be used to represent date-time values.

### Validity Periods

A domain name object MAY have a specified validity period.

Validity periods are measured in years or months with the appropriate units specified using the ``unit`` attribute. Valid values for the ``unit`` attribute are ``y`` for years and ``m`` for months. Though current server policy only accepts periods of years. The maximum years allowed is 10.

### Authorization Information

Authorization information is associated with domain objects to facilitate transfer operations. Authorization information is assigned when a domain object is created and it might be updated in the future. The authorization mechanism chosen is password-based. With the following restrictions: 

* Must not be empty
* Must not be longer than 64 characters
* Must be composed by alphabetic characters.
``<domain:renew>`` transformation command has been implemented based on [RFC 5731, Section 3.2.3](http://tools.ietf.org/html/rfc5731#section-3.2.3)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/domain/renew)

===

Quoting the previously mentioned RFC:

```
The EPP <renew> command provides a transform operation that allows a
client to extend the validity period of a domain object.  
```

### Request Structure

The ``<renew>`` command MUST contain a ``<domain:renew>`` element that identifies the domain namespace. It contains the following elements:

* ``<domain:name>`` containing the fully qualified name of the domain object whose validity period is to be extended.
* ``<domain:curExpDate>`` containing the date on which the current validity period ends. This value ensures that repeated ``<renew>`` commands do not result in multiple, unanticipated successful renewals.
* OPTIONAL ``<domain:period>`` element that contains the number of units to be added to the registration period of the domain object.

### Response Structure

The EPP ``<resData>`` will contain a child ``<domain:renData>`` that identifies the domain namespace. It contains:

* ``<domain:name>`` containing the fully qualified name of the domain object.
* OPTIONAL ``<domain:exDate>`` containing the date and time identifying the end of the domain object's registration period.

### Valid examples

### Invalid examples


``<domain:create>`` transformation command has been implemented based on [RFC 5731, Section 3.2.1](http://tools.ietf.org/html/rfc5731#section-3.2.1)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/domain/create)

===

Quoting the previously mentioned RFC:

```
The EPP <create> command provides a transform operation that allows a
client to create a domain object. 
```

### Request Structure

The ``<create>`` command MUST contain a ``<domain:create>`` element that identifies de domain namespace. The ``<domain:create>`` contains:

* ``<domain:name>`` contains the fully qualified name of the domain object to be created.
* OPTIONAL:
    * ``<domain:period>`` containing the initial registration period of the domain object. Server may define a default initial registration period if not specified by the client.
    * ``<domain:ns>`` following the format specified at [[RFC Section 1.1 - Link Pending]()]

### Response Structure

### Examples of valid Requests

### Examples of invalid Requests



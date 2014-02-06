``<host:update>`` transformation command has been implemented based on [RFC 5732, Section 3.2.5](http://tools.ietf.org/html/rfc5732#section-3.2.5)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/host/update).

===

Quoting the previously mentioned RFC:

```
The EPP <update> command provides a transform operation that allows a
client to modify the attributes of a host object.
```

### Request Structure

The ``<update>`` command MUST contain a ``<host:update>`` element that identifies the host namespace and it contains the following elements:

* ``<host:name>`` containing the fully qualified name of the host object to be updated.
* At least one of the following MUST be included, unless and ``<update>`` extension is present:
    * ``<host:add>`` containing attribute values to be added to the object.
    * ``<host:rem>`` containing attribute values to be removed from the object.
    * ``<host:chg>`` containing object attribute values to be changed.

``<host:add>`` and ``<host:rem>`` contains the following elements:

* One or more ``<host:addr>`` that will contain IP addresses to be associated with or removed from the host object accordingly. See [(host:create)](https://github.com/MindsAndMachines/epp-documentation/wiki/host:create#request-structure) to see IP address restrictions, which also applies here. See [(IP allowed formats)](https://github.com/MindsAndMachines/epp-documentation/wiki/EPP-Host-commands-common-and-miscellaneous-info#ip-addresses) for a reference on IP supported formats.

* One or more ``<host:status>`` containing status values to be associated with or removed from the object. The ``value`` attribute is the only significant part, any inner text will be ignored. See [(Possible Statuses)](https://github.com/MindsAndMachines/epp-documentation/wiki/EPP-Host-commands-common-and-miscellaneous-info#wiki-status-values).

``<host:chg>`` contains the following element:

* ``<host:name>`` containing a new fully qualified host name by which the host object will be known.

### Response Structure


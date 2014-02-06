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

    * One or more ``<host:status>`` containing status values to be associated with or removed from the object. The ``s`` attribute is the only significant part, the server will only accept ``clientDeleteProhibited`` and ``clientUpdateProhibited`` as valid statuses. See [(Possible Statuses)](https://github.com/MindsAndMachines/epp-documentation/wiki/EPP-Host-commands-common-and-miscellaneous-info#wiki-status-values).

    ``<host:chg>`` contains the following element:

    * ``<host:name>`` containing a new fully qualified host name by which the host object will be known.

        And quoting the RFC:

        ```
        Host name changes MAY require the addition or removal of IP addresses
        to be accepted by the server.  IP address association MAY be subject
        to server policies for provisioning hosts as name servers.
         
        Host name changes can have an impact on associated objects that refer
        to the host object.  A host name change SHOULD NOT require additional
        updates of associated objects to preserve existing associations, with
        one exception: changing an external host object that has associations
        with objects that are sponsored by a different client.  Attempts to
        update such hosts directly MUST fail with EPP error code 2305.  The
        change can be provisioned by creating a new external host with a new
        name and any needed new attributes, and subsequently updating the
        other objects sponsored by the client.
        ```

All ``<host:add>``, ``<host:rem>`` and ``<host:chg>`` will be processed sequentially in the order they are sent on the request.

Therefore if we send:

```
<host:add>
    <host:addr>0.0.0.0</host:addr>
</host:add>
<host:rem>
    <host:addr>0.0.0.0</host:addr>
</host:rem>
```

Result being that the host will have no new ip. On the other hand, if we swap the order of this commands:

```
<host:rem>
    <host:addr>0.0.0.0</host:addr>
</host:rem>
<host:add>
    <host:addr>0.0.0.0</host:addr>
</host:add>
```

We will end up trying to delete a non-existing entry, and later adding the entry we were trying to delete in the first place. At the end, the host will have a new IP address 0.0.0.0.

### Response Structure

When an ``<update>`` command has been processed successfully, a server MUST respond with an EPP response with no ``<resData>`` element.

### Examples of valid requests

**

### Examples of invalid requests

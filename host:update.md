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

### Response Structure

When an ``<update>`` command has been processed successfully, a server MUST respond with an EPP response with no ``<resData>`` element.

### Processing the Request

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

If any of the actions fails to be processed, none of them will be applied to the host object.

### Examples of valid requests

**Add a new Status/IP Address request**

* Request: [[Status Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/add-status-request.xml)] [[IP address Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/add-ip-address-request.xml)]

    These requests try to add a new IP address and status respectively to an already existing host.

    Adding Status 'clientUpdateProhibited':  
    ```
    <host:add>
          <host:status s='clientUpdateProhibited'>Client update prohibited</host:status>
    </host:add>
    ```    

    Adding IP 67.67.67.67:
    ```
    <host:add>
          <host:addr>67.67.67.67</host:addr>
    </host:add>
    ```

* Response: [[Status Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/add-status-response.xml)] [[P address Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/add-ip-address-response.xml)]

    Both responses are identical, as server processes the requests, it will respond with ``1000 (Command completed successfully)``

**Remove Status/IP Address request**

* Request: [[Status Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/add-status-request.xml)] [[IP Address Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/add-ip-address-request.xml)]

    These requests try to remove an IP address and an status respectively to an already existing host.

    Removing Status 'clientUpdateProhibited':  
    ```
    <host:rem>
          <host:status s='clientUpdateProhibited'></host:status>
    </host:rem>
    ```    

    Removing IP 67.67.67.67:
    ```
    <host:rem>
          <host:addr>67.67.67.67</host:addr>
    </host:rem>
    ```

* Response: [[Status Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/add-status-response.xml)] [[IP Address Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/add-ip-address-response.xml)]

    In both cases, after successfully processing the requests, the server will respond with ``1000 (Command completed successfully)``

**Change Host name request**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/chg-host-name-request.xml)

    This request will try to change ``test.dev`` host name to ``renamed.test.dev``, in order to do it, we need to include a ``<host:chg>`` after the ``<host:name>`` that identifies the host object target. And inside the ``<host:chg>``, we must include the new fully qualified host name.

    ```
    <host:chg>
          <host:name>renamed.test.dev</host:name>
    </host:chg>
    ```

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/chg-host-name-response.xml)

    After successfully processing the request, server will respond with ``1000 (Command completed successfully)``

**Multiple update request**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/multiple-update-request.xml)

    We try to apply the following actions to the host ``ns.test.dev`` in order:

    * ``<host:add>``: Add IP address 192.0.2.22 in IPv4 format and add status ``clientUpdateProhibited``
    * ``<host:rem>``: Remove IP address 1080:0:0:0:8:800:200C in IPv6 format
    * ``<host:chg>``: Change the host name to ``ns2.example.com``

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/multiple-update-response.xml)

    After successfully processing the request, server will apply all the changes in order and respond with a ``1000 (Command completed successfully)``

**Unauthorised host update**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/unauthorised-host-update-request.xml)

    Logged in as a non-admin user, and not being the sponsor of the object host.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/unauthorised-host-update-response.xml)

    The server finds out that the user has no rights to update any info related to this host. A error response will be returned with the code ``2201`` and message ``Authorisation error``

    ```
    <result code='2201'>
      <msg>Authorization error</msg>
    </result>
    ```

**Invalid: Host non-existing**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/non-existing-host-request.xml)

    Try to add an IP address to a non-existing host ``ns.nonexisting.host``.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/non-existing-host-response.xml)

    The server will respond with a ``2303 (Object does not exist)``, as the host object will not be found.

    ```
    <result code='2303'>
      <msg>Object does not exist</msg>
    </result>
    ```

**Invalid: Add or remove forbidden status request**

* Request: [[Add Status](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/add-forbidden-status-request.xml)] [[Remove Status](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/rem-forbidden-status-request.xml)]

    The statuses that a client may be able to modify are only those prefixed with ``client``, such as ``clientUpdateProhibited`` and ``clientDeleteProhibited``, see [Host Status Values](https://github.com/MindsAndMachines/epp-documentation/wiki/EPP-Host-commands-common-and-miscellaneous-info#wiki-status-values) for more info.
  
    In this case the client is trying to add or remove an 'ok' status ``<host:status s='ok'></host:status>``.  

* Response: [[Add Status](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/add-forbidden-status-response.xml)] [[Remove Status](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/rem-forbidden-status-response.xml)]

    The server will respond with a ``2004`` error code and a message explaining that ``Parameter value range error`` as that status is not removable or insertable by the client.

    ```
    <result code='2004'>
      <msg>Parameter value range error</msg>
    </result>
    ```

**Change host name involves changes in other objects sponsored by different user**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/change-host-name-involves-other-user-changes-request.xml)

    We try to modify a host name, which involves modifications in other server objects which we are not sponsors of.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/change-host-name-involves-other-user-changes-response.xml)

    The server detect that there are association with another objects which we don't have rights to modify. Therefore the server will respond with an error code ``2305`` and a message ``Object association prohibits operation``.

    ```
    <result code='2305'>
      <msg>Object association prohibits operation</msg>
    </result>
    ```

**Removing all addresses of an in zone host**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/rem-all-address-inzone-host-request.xml)

    We try to remove all addresses associated to an in zone host.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/rem-all-address-inzone-host-response.xml)

    The server will try to remove the IP address, detecting that as an in zone host, the needs to be associated with at least one IP address. Therefore the server will respond with an error code ``2308`` and message ``Data management policy violation; In Zone hosts must have an address``
    
    ```
    <result code='2308'>
      <msg>Data management policy violation; In Zone hosts must have an address</msg>
    </result>
    ```

### Examples of invalid requests

**Invalid: Request with no actions and no extension**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/invalid-no-actions-no-extension-request.xml)

    Trying to send an update host request, but not including any action or extension.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/invalid-no-actions-no-extension-response.xml)

    The server will respond with an error code ``2002`` and the message ``Command use error``
    
    ```
    <result code='2002'>
      <msg>Command use error</msg>
    </result>
    ```

**Invalid: Add or remove unknown status request**

* Request: [[Add Status](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/invalid-add-unknown-status-request.xml)] [[Remove Status](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/invalid-rem-unknown-status-request.xml)]

    We try to add or remove a server's unknown status ``unknownStatus`` in an update request. See [valid status info](https://github.com/MindsAndMachines/epp-documentation/wiki/EPP-Host-commands-common-and-miscellaneous-info#wiki-status-values)

* Response: [[Add Status](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/invalid-add-unknown-status-response.xml)] [[Remove Status](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/invalid-rem-unknown-status-response.xml)]

    The server will respond with an error code ``2005`` and a message ``Parameter value syntax error`` as the status is not valid.
    
    ```
    <result code='2005'>
      <msg>Parameter value syntax error</msg>
    </result>
    ```

**Invalid: Add An IP to an External host**

* Request: [[Add An IP to an External host](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/invalid-add-unknown-status-request.xml)] 

IP cannot be added to external hosts, results can be seen below.

* Response: [[Add An IP to an External host](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/update/%09add%20IP%20to%20external%20host%20response.xml)] 

    The server will respond with an error code ``2308`` and a message ``Data management policy violation; External hosts can't have addresses`` as the status is not valid.
    
    ```
  <result code="2308">
    <msg>Data management policy violation; External hosts can't have addresses</msg>
  </result>
    ```
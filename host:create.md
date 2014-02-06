``<host:create>`` transformation command has been implemented based on [RFC 5732, Section 3.2.1](http://tools.ietf.org/html/rfc5732#section-3.2.1)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/host/create).

===

Quoting the previously mentioned RFC:

```
The EPP <create> command provides a transform operation that allows a
client to create a host object.  

...

Hosts can be provisioned for use as name servers in the Domain Name
System (DNS), described in [RFC1034] and [RFC1035]. Hosts
provisioned as name servers might be subject to server-operator
policies that require or prohibit specification of IP addresses,
depending on the name of the host and the namespace in which the
server will be used as a name server.  When provisioned for use as a
name server, IP addresses are REQUIRED only as needed to produce DNS
glue records.  For example, if the server is authoritative for the
"com" namespace and the name of the server is "ns1.example.net", the
server is not required to produce DNS glue records for the name
server, and IP addresses for the server are not required by the DNS.

If the host name exists in a namespace for which the server is
authoritative, then the superordinate domain of the host MUST be
known to the server before the host object can be created.
```   

### Request Structure

The ``<create>`` MUST contain a ``<host:create>`` element that identifies the host namespace, which contains:

* A ``<host:name>`` element that contains the fully qualified name of the host object to be created.
* Zero or more ``<host:addr>`` elements that contain the IP addresses to be associated with the host. The default IP address format will be IPv4, unless otherwise stated in the ``ip`` attribute:
    * **``<host:addr>``**: Will expect the IP address to be in IPv4 format.

         ``<host:addr>192.0.2.2</host:addr>``

    * **``<host:addr ip="v4">``**: Will expect the IP address to be in IPv4 format.

         ``<host:addr ip="v4">192.0.2.29</host:addr>``

    * **``<host:addr ip="v6">``**: Will expect the IP address to be in IPv6 format.

         ``<host:addr ip="v6">1080:0:0:0:8:800:200C:417A</host:addr>``

    An unlimited number of IP Addresses may be provided.

    You can find further information on IP Address format following the link [(IP allowed formats)](https://github.com/MindsAndMachines/epp-documentation/wiki/EPP-Host-commands-common-and-miscellaneous-info#wiki-ip-addresses)

### Response Structure

When a ``<create>`` command has been processed successfully, the EPP ``<resData>`` element MUST contain a child ``<host:creData>`` element that identifies the host namespace and contains:

* A ``<host:name>`` containing the fully qualified name of the host object.
* A ``<host:crDate>`` containing the date and time of host-object creation.

### Examples of valid requests

The following examples assume that client has the rights to create those hosts, if, on the contrary, client hasn't got those rights, the response code will be ``2201 (Authorization error)``. See **Invalid: Unauthorised** below for further information.

**Delegated host valid  request**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/delegated-host-valid-request.xml)

    Requested a delegated host creation, it means that it doesn't belong to a zone managed by the server. IP Addresses **MUST NOT** be specified.

    ```
    <host:create xmlns:host='urn:ietf:params:xml:ns:host-1.0'>
        <host:name>ns1.example.com</host:name>
    </host:create>
    ```

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/delegated-host-valid-response.xml)

    As ``ns1.example.com`` zone (``.com``) is not managed by the server. The request gets successfully processed and the server responds with a result code ``1000 (Command completed successfully)``.

    It will also include, some extra information related with the creation process: ``<host:name>`` (created host name) and ``<host:crDate>`` (Creation date and time). Inside a ``<host:creData>`` tag.

    ``` 
    <host:creData xmlns:host='urn:ietf:params:xml:ns:host-1.0' xsi:schemaLocation='urn:ietf:params:xml:ns:host-1.0 host-1.0.xsd'>
        <host:name>ns1.example.com</host:name>
        <host:crDate>2014-02-05T15:49:22.0795Z</host:crDate>
    </host:creData>
    ```

**In zone host valid request**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/inzone-host-valid-request.xml)

    Requested an in zone host creation, it means that it belongs to a zone managed by the server. IP Addresses **MUST** be specified. 
    
    ```
    <host:create xmlns:host='urn:ietf:params:xml:ns:host-1.0'>
        <host:name>ns.test.dev</host:name>
        <host:addr ip='v4'>1.3.3.3</host:addr>
    </host:create>
    ```

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/inzone-host-valid-response.xml)

    Assuming that ``test.dev`` domain belongs to a zone managed by the server. IP Addresses must be provided in the request. The command gets successfully processed and the server responds with a result code ``1000 (Command completed succcessfully)``.

    It will also include, some extra information related with the creation process: ``<host:name>`` (created host name) and ``<host:crDate>`` (Creation date and time). Inside a ``<host:creData>`` tag.

    ```
    <host:creData xmlns:host='urn:ietf:params:xml:ns:host-1.0' xsi:schemaLocation='urn:ietf:params:xml:ns:host-1.0 host-1.0.xsd'>
        <host:name>ns.test.dev</host:name>
        <host:crDate>2014-02-05T17:04:58.0953Z</host:crDate>
    </host:creData>
    ```

### Examples of invalid requests

**Invalid: Unauthorised**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/invalid-unauthorised-host-creation-request.xml)

    Transform command sent to create a host, for which we are not authorized

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/invalid-unauthorised-host-creation-response.xml)

    After the request is successfully processed, we receive back a response with result code ``2201 (Authorization error)``.

    ```
    <result code='2201'>
      <msg>Authorization error</msg>
    </result>
    ```

**Invalid: Host name empty**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/invalid-host-name-empty-request.xml)

    Sending a create host request, with empty host name ``<host:name> </host:name>``.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/invalid-host-name-empty-response.xml)

    The command gets processed successfully, and server responds with an error code ``2005 (Parameter value syntax error)``

    ```
    <result code='2005'>
      <msg>Parameter value syntax error</msg>
    </result>
    ```

**Invalid: Host already exists**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/invalid-host-already-exists-request.xml)

    We try to create a host that already exists on the server.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/invalid-host-already-exists-response.xml)

    After successfully processing the request, the server responds with an error code ``2302 (Object exists)``.

    ```
    <result code='2302'>
      <msg>Object exists</msg>
    </result>
    ```

**Invalid: Host name invalid**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/invalid-host-name-invalid-request.xml)
   
    We attempt to register an invalid host name.

    ```
    <host:create xmlns:host='urn:ietf:params:xml:ns:host-1.0'>
        <host:name>test</host:name>
    </host:create>
    ```

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/invalid-host-name-invalid-response.xml)

    After successfully processing the request, the server responds with an error code ``2005 (Parameter value syntax error)``

    ```
    <result code='2005'>
      <msg>Parameter value syntax error</msg>
    </result>
    ```

**Invalid: Incorrect IP address format**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/invalid-ip-address-format-incorrect-request.xml)

    We try to register an in zone host, with incorrectly formatted IP address.

    ```
    <host:create xmlns:host='urn:ietf:params:xml:ns:host-1.0'>
        <host:name>ns.test.dev</host:name>
        <host:addr ip="v4">9999.12.1.1</host:addr>
    </host:create>
    ```

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/invalid-ip-address-format-incorrect-response.xml)

    After successfully processing the request, server will respond with an error code ``2004 (Parameter value range error; (X.X.X.X) is not a valid, public ip)``

    ```
    <result code='2004'>
      <msg>Parameter value range error; (9999.12.1.1) is not a valid, public ip</msg>
    </result>
    ```

**Invalid: Host in the zone, with no addresses associated**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/invalid-inzone-host-no-addresses-request.xml)

    We try to register an in zone host, but we don't provide any IP addresses.

    ```
    <host:create xmlns:host='urn:ietf:params:xml:ns:host-1.0'>
        <host:name>ns13.name.test</host:name>
    </host:create>
    ```

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/invalid-inzone-host-no-addresses-response.xml)

    After successfully processing the request, the server responds with an error code ``2003 (Required parameter missing; In zone host requires IP addresses)``

    ```
    <result code='2003'>
      <msg>Required parameter missing; In zone host requires IP addresses</msg>
    </result>
    ```

**Invalid: Host in the zone, with no superordinate domain**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/invalid-inzone-host-no-superordinate-domain-request.xml)

    We try to register a host, for which there is no superordinate domain at the server.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/invalid-inzone-host-no-superordinate-domain-response.xml)

    After successfully processing the request, the server responds with an error code ``2201 (Authorization error)``

    ```
    <result code='2201'>
      <msg>Authorization error</msg>
    </result>
    ```

**Invalid: Delegated host with address associated**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/invalid-delegated-host-with-address-request.xml)

    We try to register a delegated host and we provide IP Address.

    ```
    <host:create xmlns:host='urn:ietf:params:xml:ns:host-1.0'>
        <host:name>ns10.example.com</host:name>
        <host:addr ip='v4'>192.0.2.2</host:addr>
    </host:create>
    ```

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/create/invalid-delegated-host-with-address-response.xml)

    The server, after successfully processing the request, rejects it with an error code ``2004 (Parameter value range error; Delegated host must not supply IP addresses)``

    ```
    <result code='2004'>
      <msg>Parameter value range error; Delegated host must not supply IP addresses</msg>
    </result>
    ```

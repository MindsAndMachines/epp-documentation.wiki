``<host:info>`` query command has been implemented based on [RFC 5732, Section 3.1.2](http://tools.ietf.org/html/rfc5732#section-3.1.2)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/host/info)

===

Quoting, the previously mentioned RFC:

```
The EPP <info> command is used to retrieve information associated with a host object.
```

### Request Structure

As stated in the RFC:

```
In addition to the standard EPP command elements, the <info> command
MUST contain a <host:info> element that identifies the host namespace.
The <host:info> element contains the following child elements:

   - A <host:name> element that contains the fully qualified name of
     the host object for which information is requested.
```

### Response Structure

When an <info> command has been processed successfully, the EPP ``<resData>`` element must contain a child <host:infData> element that identifies the host namespace and contains the following child elements:

* ``<host:name>`` containing the fully qualified name of the host object.
* ``<host:roid>`` containing the Repository Object Identifier assigned to the host object when the object was created.
* One or more ``<host:status>`` describing the status of the host object, [(Possible Statuses)](https://github.com/MindsAndMachines/epp-documentation/wiki/EPP-Host-commands-common-and-miscellaneous-info#wiki-status-values).
* Zero or more ``<host:addr>`` containing the IP addresses associated with the host object, [(IP allowed formats)](https://github.com/MindsAndMachines/epp-documentation/wiki/EPP-Host-commands-common-and-miscellaneous-info#wiki-status-values)
* ``<host:clID>`` containing the identifier of the sponsoring client.
* ``<host:crID>`` containing the identifier of the client that created the host object.
* ``<host:crDate>`` containing host object creation date and time
* ``<host:upID>`` containing the client's identifier that last updated the host object. If the host object has never been updated, this element MUST NOT be present.
* ``<host:upDate>`` containing the last time and date that the host object has been updated. If the host object has never been updated, this element MUST NOT be present.
* ``<host:trDate>`` containing the date and time of the most recent successful host object transfer. This element MUST NOT be provided if the host object has never been transferred. From RFC:

    ```
    Note that host objects MUST NOT be transferred directly; host 
    objects MUST be transferred implicitly when the host object's
    superordinate domain object is transferred. Host object that are
    subject to transfer when transferring a domain object are listed 
    in the response to an EPP <info> command performed on the domain
    object.
    ```

### Examples of valid requests

**Requesting one host's info**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/info/Info_request_valid.xml)

    Requesting info for host ``ns1.example``.

    ```
    <host:info xmlns:host="urn:ietf:params:xml:ns:host-1.0">
         <host:name>ns1.example</host:name>
    </host:info>
    ```

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/info/Info_response_valid.xml)

    After successfully processing the request, server will respond with a 1000 code and a message ``Command completed successfully``

    Furthermore, it will include the info available for the host requested inside the ``<host:infData>`` tag:

    ```
    <host:infData xmlns:host="urn:ietf:params:xml:ns:host-1.0" xsi:schemaLocation="urn:ietf:params:xml:ns:host-1.0 host-1.0.xsd">
        <host:name>ns1.example</host:name>
        <host:roid>64-Minds</host:roid>
        <host:status s="ok">No changes pending</host:status>
        <host:clID>dev1</host:clID>
        <host:crID>dev1</host:crID>
        <host:crDate>2013-11-03T14:39:40.0088Z</host:crDate>
    </host:infData>
    ```

### Examples of invalid requests

**Invalid: Requesting info for an empty host name**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/info/Info_request_nohostname.xml)

    Requesting info for an empty host name.

    ```
    <host:info xmlns:host="urn:ietf:params:xml:ns:host-1.0">
         <host:name> </host:name>
    </host:info>
    ```

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/info/Info_response_nohostname.xml)

    In this case, server will return a 2003 error code, with the message ``Required parameter missing``

    ```
    <result code='2003'>
      <msg>Required parameter missing</msg>
    </result>
    ```

**Invalid: Requesting one non-existing host info**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/info/Info_request_nonexisting_host.xml)

    Request info for a host that doesn't exist in the server (``ns1.example.com``).

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/info/Info_response_nonexisting_host.xml)

    In this case, server will return a 2303 error code with an error message ``Object does not exist``

    ```
    <result code='2303'>
      <msg>Object does not exist</msg>
    </result>
    ```

**Invalid: Requesting multiple host info**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/info/Info_request_multiple_host_invalid.xml)

    Requesting info for multiple hosts, in this example, hosts ``ns1.basic`` and ``ns2.basic``.

    ```
    <host:info xmlns:host='urn:ietf:params:xml:ns:host-1.0'>
        <host:name>ns1.basic</host:name>
        <host:name>ns2.basic</host:name>
    </host:info>
    ```

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/info/Info_response_multiple_host_invalid.xml)

    As RFC states, multiple hosts info request is not supported. Therefore, server will return an error code 2003.

    ```
    <result code='2003'>
      <msg>Required parameter missing</msg>
    </result>
    ```

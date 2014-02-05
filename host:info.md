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
* One or more ``<host:status>`` describing the status of the host object.
* Zero or more ``<host:addr>`` containing the IP addresses associated with the host object.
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

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/info/Info_response_valid.xml)

### Examples of invalid requests

**Requesting info for an empty host name**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/info/Info_request_nohostname.xml)

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/info/Info_response_nohostname.xml)

**Requesting one non-existing host info**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/info/Info_request_nonexisting_host.xml)

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/info/Info_response_nonexisting_host.xml)

**Requesting multiple host info**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/info/Info_request_multiple_host_invalid.xml)

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/info/Info_response_multiple_host_invalid.xml)

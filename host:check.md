``<host:check>`` query command has been implemented based on the [RFC 5732, section 3.1.1](http://tools.ietf.org/html/rfc5732#section-3.1.1)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/host/check).

===

Quoting, the previously mentioned RFC:
```
The EPP <check> command is used to determine if an object can be
provisioned within a repository.  It provides a hint that allows a
client to anticipate the success or failure of provisioning an object
using the <create> command, as object-provisioning requirements are
ultimately a matter of server policy
```

Please note that this command provides just a ***hint***. Due to the nature of how EPP operates, it might be possible that from the time of running ``<host:check>`` command to the time of running ``<host:create>``, somebody else might already registered that host, in which case the ``<host:create>`` command will fail with appropriate error message, stating that the host is already in use.
 
### Request Structure

In addition to the standard EPP command elements, the ``<host:check>`` must contain:

* One or more ``<host:name>`` elements that contain the fully qualified names of the host objects to be queried.

### Response Structure

Taken from the RFC:
```
When a <check> command has been processed successfully, the EPP 
<resData> element MUST contain a child <host:chkData> element that 
identifies the host namespace.  The <host:chkData> element contains
 one or more <host:cd> elements that contain the following child 
elements:

   -  A <host:name> element that contains the fully qualified name of
      the queried host object.  This element MUST contain an "avail"
      attribute whose value indicates object availability (can it be
      provisioned or not) at the moment the <check> command was
      completed.  A value of "1" or "true" means that the object can be
      provisioned.  A value of "0" or "false" means that the object
      cannot be provisioned.

   -  An OPTIONAL <host:reason> element that MAY be provided when an
      object cannot be provisioned.  If present, this element contains
      server-specific text to help explain why the object cannot be
      provisioned.  This text MUST be represented in the response
      language previously negotiated with the client; an OPTIONAL "lang"
      attribute MAY be present to identify the language if the
      negotiated value is something other than the default value of "en"
      (English).
```

### Examples of valid requests

**Checking availability of a single host**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/check/single-host-valid-request.xml)

    In this case, we are using the command ``<check>`` to check if host ``ns1.example.com`` is in use.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/check/single-host-valid-response.xml)

    After successfully processing the request, the server will respond with the result code 1000 and a message indicating that "Command completed successfully".

    Inside ``<host:chkData>`` we have only one ``<host:cd>`` entry which holds the response ``<host:name>`` with the attribute ``avail`` equals to 1, which indicates that the host is **not** in use. Assuming that the host is available.

    ```
    <host:cd>
         <host:name avail='1'>ns1.example.com</host:name>
    </host:cd>
    ```

**Checking availability for multiple hosts**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/check/multiple-host-check-request.xml)

    Now we send a multiple host request, in which we query for the availability of hosts ``ns1.example.com`` and ``ns2.test.dev``. 

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/check/multiple-host-check-response.xml)

    After successfully processing the request, the server will respond with the result code 1000 and a message indicating that "Command completed successfully".

    Inside ``<host:chkData>`` we have two ``<host:cd>`` entries, one per host availability request:
    * ``ns1.example.com``: the ``<host:name>`` tag contains the attribute ``avail`` equals to 1, which indicates that the host is **not** in use.
    ```
    <host:cd>
         <host:name avail='1'>ns1.example.com</host:name>
    </host:cd>
    ```
    * ``ns2.test.dev``: the ``<host:name>`` tag contains the attribute ``avail`` equals to 0, which means that the host is not available. And it also contains a ``<host:reason>`` tag in which we can find the reason why the host is not available. In this case: "The host already exists"
    ```
    <host:cd>
         <host:name avail='0'>ns2.test.dev</host:name>
         <host:reason>The host already exists</host:reason>
    </host:cd>
    ```

### Examples of invalid requests

**Invalid: not asking for any host name**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/check/invalid-no-host-names-request.xml)

    This is a ``<host:check>`` request with no ``<host:name>`` tags.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/check/invalid-no-host-names-response.xml)

    After successfully processing the request, the server responds with a 2001 error code (``Command syntax error``)

    ```
    <result code='2001'>
        <msg>Command syntax error</msg>
    </result>
    ```

**Invalid: ``<host:name>`` tag empty**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/check/invalid-empty-hostname-request.xml)

    This is a ``<host:check>`` request with an empty ``<host:name>`` tag.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/host/check/invalid-empty-hostname-response.xml)

    After successfully processing the request, the server responds with a 2003 error code (``Required parameter missing``)

    ```
    <result code='2003'>
      <msg>Required parameter missing</msg>
    </result>
    ```
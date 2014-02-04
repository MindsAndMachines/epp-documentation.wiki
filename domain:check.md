``<domain:check>`` query command has been implemented based on the [RFC 5731, section 3.1.1](http://tools.ietf.org/html/rfc5731#section-3.1.1)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/domain/check).

===

Quoting, the previously mentioned RFC:
```
The EPP <check> command is used to determine if an object can be
   provisioned within a repository.  It provides a hint that allows a
   client to anticipate the success or failure of provisioning an object
   using the <create> command, as object-provisioning requirements are
   ultimately a matter of server policy.
```

Please note that this command provides just a ***hint***. Due to the nature of how EPP operates, it might be possible that from the time of running ``<domain:check>`` command to the time of running ``<domain:create>``, somebody else might already registered the name, in which case the ``<create>`` command will fail with appropriate error message, stating that the name is already taken.


### Request Structure
In addition to the standard EPP elements, ``<check>`` command must have:
* one or more ``<domain:name>`` elements that contain the fully qualified names of the domain objects to be queried.

### Response Structure
As stated in the RFC:

```
When a <check> command has been processed successfully, the EPP
   <resData> element MUST contain a child <domain:chkData> element that
   identifies the domain namespace.  The <domain:chkData> element
   contains one or more <domain:cd> elements that contain the following
   child elements:

   -  A <domain:name> element that contains the fully qualified name of
      the queried domain object.  This element MUST contain an "avail"
      attribute whose value indicates object availability (can it be
      provisioned or not) at the moment the <check> command was
      completed.  A value of "1" or "true" means that the object can be
      provisioned.  A value of "0" or "false" means that the object can
      not be provisioned.

   -  An OPTIONAL <domain:reason> element that MAY be provided when an
      object cannot be provisioned.  If present, this element contains
      server-specific text to help explain why the object cannot be
      provisioned.  This text MUST be represented in the response
      language previously negotiated with the client; an OPTIONAL "lang"
      attribute MAY be present to identify the language if the
      negotiated value is something other than the default value of "en"
      (English).
```

===

### Examples of valid requests

**Checking availability of single domain:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/check/check_single_domain.xml)

    In this case we are asking to ``<check>`` if domain with name ``domain.tld`` is available to be provisioned.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/check/check_single_domain_response.xml)

    After successfully processing the request, server will respond with a response containing response code ``1000`` and (assuming that domain name was available), a ``<cd>`` node: 
    
        ```    
        <domain:cd>
          <domain:name avail='1'>domain.tld</domain:name>
        </domain:cd>
        ``` 


**Checking availability of multiple domains:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/check/check_multiple_domains.xml)

    In this case we are asking to ``<check>`` if three domain names are available to be provisioned, but:
    
    * ``example.tld`` will be available
    * ``example.secondtld`` will already be registered
    * ``example2.thirdtld`` will have a ``tld`` (``thirdtld``) not supported for given server.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/check/check_multiple_domains_response.xml)

    After successfully processing the request, server will respond with a response containing response code ``1000`` and:

    * if name is available (as with ``example.tld``), a ``<domain:cd>`` node with:

        ```    
        <domain:cd>
          <domain:name avail='1'>example.tld</domain:name>
        </domain:cd>
        ``` 

        * please note that there is no ``<domain:reason>`` given in this case.

    * if name is not available (as with ``example.secondtld``), a ``<domain:cd>`` node with:

        ```    
        <domain:cd>
          <domain:name avail='0'>example.secondtld</domain:name>
          <domain:reason>the domain exists</domain:reason>
        </domain:cd>
        ``` 

    * if ``tld`` is not supported by given server, a ``<domain:cd>`` node with:

        ```
        <domain:cd>
          <domain:name avail='0'>example2.thirdtld</domain:name>
          <domain:reason>zone is not supported</domain:reason>
        </domain:cd>
        ```

===

### Examples of invalid requests

**Invalid: not giving a ``tld`` for domain name**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/check/invalid_check_domain_without_tld.xml)

    This is a ``<check>`` request which is specifying only domain name, without a ``tld``.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/check/invalid_check_domain_without_tld_response.xml)

    After successfully processing the request, server did respond with response code ``1000`` and an EPP response containing:
 
    ```
    <domain:cd>
      <domain:name avail='0'>domain</domain:name>
      <domain:reason>zone is not supported</domain:reason>
    </domain:cd>
    ```


**Invalid: not asking for any domain names**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/check/invalid_check_domain_not_specifying_any_name.xml)

    This is a ``<check>`` request which is not asking for any domain names.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/check/invalid_check_domain_not_specifying_any_name_response.xml)

    After successfully processing the request, server did respond with an error code ``2001`` (``command syntax error``) and an EPP response containing the following message:
 
    ```
    <result code='2001'>
      <msg>Command syntax error; at least one name is expected</msg>
    </result>
    ```

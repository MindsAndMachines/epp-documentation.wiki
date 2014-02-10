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

**Renew domain with default period**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/renew-default-period-request.xml)

    Trying to renew a domain, as the request doesn't specify a particular renewal length, the server will pick  a default renewal length up from the registrar/zone pricing rules. In this particular case, 1 year.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/renew-default-period-response.xml)

    After successfully processing the request, and updating the domain expiration date, the server responds with a ``1000 (Command completed successfully)``, indicating the new expiration date:

    ```
    <resData>
      <domain:renData xmlns:domain='urn:ietf:params:xml:ns:domain-1.0' xsi:schemaLocation='urn:ietf:params:xml:ns:domain-1.0 domain-1.0.xsd'>
        <domain:name>epptest34.kiwi</domain:name>
        <domain:exDate>2018-02-10T14:11:20.0243Z</domain:exDate>
      </domain:renData>
    </resData>
    ```

**Renew domain for 3 years**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/renew-three-years-period-request.xml)

    Trying to renew a domain, this time specifying the renewal length in the request. 3 years.

    ```
    <domain:renew xmlns:domain='urn:ietf:params:xml:ns:domain-1.0'>
        <domain:name>epptest34.kiwi</domain:name>
        <domain:curExpDate>2018-02-10T14:11:20.0243Z</domain:curExpDate>
        <domain:period unit='y'>3</domain:period>
    </domain:renew>
    ```

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/renew-three-years-period-response.xml)

    After successfully processing the request and adding 3 years to the domain's expiration date, the server responds with a ``1000 (Command completed successfully)``, indicating the new expiration date:

    ```
    <resData>
      <domain:renData xmlns:domain='urn:ietf:params:xml:ns:domain-1.0' xsi:schemaLocation='urn:ietf:params:xml:ns:domain-1.0 domain-1.0.xsd'>
        <domain:name>epptest34.kiwi</domain:name>
        <domain:exDate>2021-02-10T14:11:20.0243Z</domain:exDate>
      </domain:renData>
    </resData>
    ```

**Renew a non-existing domain**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/non-existing-domain-request.xml)

    Trying to renew a domain that is not known to the server.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/non-existing-domain-response.xml)
  
    After not finding the domain, the server will respond with an error: ``2303 (Object does not exist)``

**Incorrect current expiration date**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/incorrect-current-expiration-date-supplied-request.xml)

    Normal renewal request, in which the ``<domain:curExpDate>`` is incorrect.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/incorrect-current-expiration-date-supplied-response.xml)

    As the current expiration date is incorrect, the server responds with an error: ``2306 (Parameter value policy error; Expiry date supplied is not the date on record.``

**Unauthorised domain renewal**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/unauthorised-domain-renewal-request.xml)

    The logged in client has no admin rights or domain's zone admin rights, and it's not the domain's sponsor. Even though he tries to renew that domain.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/unauthorised-domain-renewal-response.xml)

    As expected, server will reject the request, with an error code `2201 (Authorization error)`

**Status prevents renewal**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/status-prevents-renewal-request.xml)

    Domain's current status list, includes serverProhibitedRenewal. Even though, we try to renew it.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/status-prevents-renewal-response.xml)

    As expected, renewal request will be rejected, and the respond code will be ``2304 (Object status prohibits operation)``

**Maximum renewal period exceeded**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/maximum-renewal-period-exceeded-request.xml)

    Trying to renew a domain beyond the maximum registration period.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/maximum-renewal-period-exceeded-response.xml)

    Server will respond with an error: ``2306 (Parameter value policy error; epptest34.kiwi can be renewed max for 10 years from it's registration date``

**Credit limit exceeded**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/credit-limit-exceeded-request.xml)

    Request trying to renew a domain which its zone for this client is about to overcome its credit limit.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/credit-limit-exceeded-response.xml)

    Server responds with an error: ``2104 (Billing failure; Will exceed credit limit)``

### Invalid examples

**Invalid: Empty domain name**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/invalid-empty-domain-name-request.xml)

    Trying to make a renewal request of an empty domain name.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/invalid-empty-domain-name-response.xml)

    Server responds with an error: ``2003 (Required parameter missing)`` as domain name must not be empty.

**Invalid: No Current expiration date set**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/invalid-no-curExpDate-request.xml)

    Request made without the mandatory field ``<domain:curExpDate>``.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/invalid-no-curExpDate-response.xml)

    As no current expiration date is set on the request, the server can't process it, and will respond with an error: ``2003 (Requited parameter missing)``

** Invalid: Incorrect period unit/length combination**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/invalid-period-unit-length-invalid-request.xml)

    The period specified in the ``<domain:period>`` tag of the request is not allowed.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/invalid-period-unit-length-invalid-response.xml)

    Server can't use the period specified, so it will respond with an error: ``2005 (Parameter value syntax error; Given combination of unit and length is invalid.``

**Invalid: Registration period unit is unknown or invalid**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/invalid-registration-period-unit-invalid-request.xml)

    We try to renew a domain for 3 hours ``unit="h"``, it is not valid as server only accepts years for renewals.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/renew/maximum-renewal-period-exceeded-response.xml)

    Server will respond with an error ``2306 (Parameter value range error; Invalid registration period units)`` as he won't be able to use the period provided in the request.

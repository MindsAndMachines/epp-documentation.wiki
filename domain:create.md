``<domain:create>`` transformation command has been implemented based on [RFC 5731, Section 3.2.1](http://tools.ietf.org/html/rfc5731#section-3.2.1)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/domain/create)

===

Quoting the previously mentioned RFC:

```
The EPP <create> command provides a transform operation that allows a
client to create a domain object. 
```

It will, if the zone the domain belongs to is in "Only Application" period, create an application, instead of a Domain.

There are several reasons why a domain create command may not succeed, including:

* Incorrect contact or registrant details provided
* Domain name format incorrect
* Domain not belonging to any zone managed by the server.
* Exceeding credit limit for that client/zone
* Minimal or Maximum registration period not met.
* No pricing settings for client.
* Domain name may be considered profane and therefore not admitted.
* Client may not be authorised to register a domain for that zone, in order to create a Domain, client must have "Registrar rights" for the domain's zone. Or be that zone administrator.
* Domain already registered.
* Zone period accepting applications only, but not accepting application duplicates.
* Particular server or zone policy may force the use of certain extension

See [Valid](#wiki-examples-of-valid-requests) and [Invalid](#wiki-examples-of-invalid-requests) examples for some examples on these issues.

### Request Structure

The ``<create>`` command MUST contain a ``<domain:create>`` element that identifies de domain namespace. The ``<domain:create>`` contains:

* ``<domain:name>`` contains the fully qualified name of the domain object to be created.
* ``<domain:registrant>`` containing the identifier for contact object to be associated with domain object as object registrant. Such contact MUST be known to the server before the contact object can be associated with the domain object. 

* OPTIONAL:
    * ``<domain:period>`` containing the initial registration period of the domain object. Server may define a default initial registration period if not specified by the client. More info at [[Validity Periods](https://github.com/MindsAndMachines/epp-documentation/wiki/EPP-Domain-commons#wiki-validity-periods)]
    * ``<domain:ns>`` following the format specified at [[Host Objects format](https://github.com/MindsAndMachines/epp-documentation/wiki/EPP-Domain-commons#wiki-host-objects-format)]. A host object MUST be known to the server before the host object can be associated with a domain object.
    * Zero or more ``<domain:contact>`` containing the identifiers for other contact objects to be associated with the domain object. Contact object identifiers MUST be known to the server before the contact object can be associated with the domain object.
    * ``<domain:authInfo>`` containing authorisation information to be associated with the domain object. It must include a ``<domain:pw>`` containing the password. More info at [[Authorization information](https://github.com/MindsAndMachines/epp-documentation/wiki/EPP-Domain-commons#wiki-authorization-information)]

If no ``<domain:authInfo>`` is provided, server will create a random one, and the sponsoring client may then do a ``<domain:info>`` request to retrieve it.

### Response Structure

When a ``<domain:create>`` command has been successfully processed, the EPP ``<resData>`` element MUST contain a child ``<domain:creData>`` element that identifies the domain namespace, which contains:

* ``<domain:name>`` containing the fully qualified name of the domain object.
* ``<domain:crDate>`` containing the date and time of domain object creation.
* OPTIONAL ``<domain:exDate>`` containing the date an time identifying the end of the domain object's registration period.

An EPP error response MUST be returned if a ``<create>`` command cannot be processed for any reason.

### Examples of valid Requests

**Simplest create domain command**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/create-domain-with-name-registrant-request.xml)

    The simplest create command, it only includes ``<domain:name>`` and ``<domain:registrant>`` tags. It will use default registration period and generate an authInfo password.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/create-domain-with-name-registrant-response.xml)

    After successfully processing the request, it will respond with a ``1000 (Command completed successfully)``

**Domain duplicated**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/domain-duplicated-request.xml)

    Assuming that ``epptest.test`` is already a known domain object to the server. We try to register it again.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/domain-duplicated-response.xml)

    Server responds with an error code `2302 (Object exists; domain already exists)`.

**Unknown contact request**

* Request: [[1](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/unknown-contact-request.xml)] [[2](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/unknown-registrant-request.xml)]

    Assuming that the contact id ``Unknown`` is an unknown contact object to the server. We try to register a domain with that contact as ``admin`` on one of the requests, on the other, we try that contact as registrant.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/unknown-contact-response.xml)

    In both cases, server responds with an error code `2303 (Object does not exists; contact is not existing in the system: Unknown)`.

**Unauthorised domain creation**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/unauthorised-domain-creation-request.xml)

    Client logged in, is not registrar or admin of ``.test``.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/unauthorised-domain-creation-response.xml)

    Server rejects the request with an ``2201 (Authorization error; no permissions to create this domain)``.

    ```
    <result code='2201'>
      <msg>Authorization error; no permissions to create this domain</msg>
    </result>
    ```

**Profane domain name**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/profane-name-request.xml)

    Server has a forbidden domain name rule set to prevent certain domain names from being registered, the domain name we try to register now meets one of the rules.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/profane-name-response.xml)

    Server will reject the request, responding with an ``2308 (Data management policy violation; name is profane)``

    ```
    <result code='2308'>
      <msg>Data management policy violation; name is profane</msg>
    </result>
    ```

**Non existing host**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/non-existing-host-obj-request.xml)

    Trying to register a domain name,  with an nameserver associated which isn't known to the server ``onenonexistinghost.tested``.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/non-existing-host-obj-response.xml)

    Server will reject the request, with an error code ``2303 (Object does not exist; host doesn't exist: onenonexistinghost.tested)``

**Minimum registration period not meet**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/minimum-registration-period-request.xml)

    Server's zone policy states that **minimum** registration period for .dev is 3 years, but we try to register a domain belonging to that zone for only 2 years.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/minimum-registration-period-response.xml)

    Server responds with a ``2306 (Parameter value policy error; registrations in this zone must be for 3 years or more)``

    ```
    <result code='2306'>
      <msg>
        Parameter value policy error; registrations in this zone must be for 3
        years or more.
      </msg>
    </result>
    ```

**Maximum registration period exceeded**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/maximum-registration-zone-registrar-request.xml)

    Server's zone policy states that **maximum** registration period for .dev is 3 years, but we try to register a domain belonging to that zone for 5 years.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/maximum-registration-zone-registrar-response.xml)

    Server responds with a ``2306 (Parameter value policy error; registrations in this zone and registrar can be done max for 3 years or more)``

    ```
    <msg>
        Parameter value policy error; registrations in this zone and registrar
        can be done max for 3 years or more.
    </msg>
    ```

**No pricing for client and zone set**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/no-pricing-for-client-and-zone-request.xml)

    We try to create a domain which its zone has no pricing settings for the client.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/no-pricing-for-client-and-zone-response.xml)

    Server will respond with a ``2400 (Command failed Could not locate pricing for this user)``

**Credit limit exceeded**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/credit-limit-exceeded-request.xml)

    Client tries to create a domain which belongs to a zone for which the client has no credit left.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/credit-limit-exceeded-response.xml)

    Server will try to register the domain, but as it won't be able to charge the client, it will respond with ``2104 (Billing failure; will exceed credit limit)`` and no domain will be created.

**No matching period phase**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/no-matching-period-phase-request.xml)

    We try to register a domain for which there is no open period phase at the registering date.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/no-matching-period-phase-response.xml)
    
    Server tries to find the period phase that matches the current date, but as it won't be able to find one opened, it will respond with an ``2001 (Command syntax error; no matching period phase)``.

**TMCH extension required**

* Request: [[Token validation required](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/token-validation-required-request.xml)] [[Claims details required](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/claims-details-required-request.xml)]

    Due to server policy, it may be required to use some extension, in this both cases, due to different reasons server requires the Launch extension added to this command.

    In the first case, as token validation is required for the period phase that matches the request. The only way to provide the token is using the Launch extension.

    In the second case, period phase requires CNID (Claims Notice Identifier) and it's on the Domain Name List.

* Response: [[Token validation required](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/token-validation-required-response.xml)] [[Claims details required](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/claims-details-required-response.xml)]

    Server responses are:

    In the first case returns a message with error code ``2001`` and message ``Command syntax error; registration requires submission of token and usage of EPP Launch Extension``.

    ```
    <result code='2001'>
      <msg>
        Command syntax error; registration requires submission of token and
        usage of EPP Launch Extension
      </msg>
    </result>
    ```

    In the second case returns the same error code ``2001`` and message ``Command syntax error; Claims details are required for domain name testand validate.dev!``

    ```
    <result code='2001'>
      <msg>
        Command syntax error; Claims details are required for domain name
        testandvalidate.dev!
      </msg>
    </result>
    ``` 

### Examples of invalid Requests

**Invalid: Auth info longitude exceeded**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/invalid-auth-info-incorrect-request.xml)

    Client tries to set an AuthInfo Password too big.

    ```
    <domain:authInfo>
        <domain:pw>    
            ThisAuthenticationInfoPasswordIsInvalidBecauseItExceeds64CharactersSimplyTooBig 
        </domain:pw>
    </domain:authInfo>
    ```

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/invalid-auth-info-incorrect-response.xml)

    Server will reject the request and respond with a ``2005 (Parameter value syntax error; AuthInfo PW is too long``

**Invalid: Domain name invalid**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/invalid-domain-name-invalid-request.xml)

    Trying to register an invalid domain name: ``invalid``.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/invalid-domain-name-invalid-response.xml)

    Server will try to process the request, but it will fail with an error code ``2400``.

**Invalid: No domain name**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/invalid-no-domain-name-request.xml)

    Sending a ``<domain:create>`` request but we don't include a ``<domain:name>`` tag.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/invalid-no-domain-name-response.xml)

    Server will try to process the request, but it will fail with an error code ``2400``.

**Invalid: No registrant**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/invalid-no-registrant-request.xml)

    Trying to register a domain with no registrant. But registrant field is mandatory.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/invalid-no-registrant-response.xml)

    Server will detect that a required parameter is missing, and will respond with an error code ``2003 (Required parameter missing; registrant is missing)``.

**Invalid: Contact type invalid**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/invalid-contact-type-request.xml)

    Client tries to register a domain including a custom contact type ``unknown``.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/create/invalid-contact-type-response.xml)

    As server doesn't know that contact type, it is not able to register it, so it will reject the request and respond to the client with an error code ``2004 (Parameter value range error)``

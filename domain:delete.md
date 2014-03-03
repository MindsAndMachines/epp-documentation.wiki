``<domain:delete>`` transformation command has been implemented based on [RFC 5731, Section 3.2.2](http://tools.ietf.org/html/rfc5731#section-3.2.2)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/domain/delete)

===

### Request Structure

```
The EPP <delete> command provides a transform operation that allows a
   client to delete a domain object.  In addition to the standard EPP
   command elements, the <delete> command MUST contain a <domain:delete>
   element that identifies the domain namespace.  The <domain:delete>
   element contains the following child elements:

   -  A <domain:name> element that contains the fully qualified name of
      the domain object to be deleted.

   A domain object SHOULD NOT be deleted if subordinate host objects are
   associated with the domain object.  For example, if domain
   "example.com" exists and host object "ns1.example.com" also exists,
   then domain "example.com" SHOULD NOT be deleted until host
   "ns1.example.com" has either been deleted or renamed to exist in a
   different superordinate domain.  A server SHOULD notify clients that
   object relationships exist by sending a 2305 error response code when
   a <delete> command is attempted and fails due to existing object
   relationships.  Delegated and subordinate host objects associated
   with a domain object can be determined using the <info> query command
   for the domain object.

```

**Points Of Interest**:

* only registrars who are the sponsoring clients or administrators can issue ``<domain:delete>`` command for that specific domain - in all other cases result code **``2201``** (**``authorization error``**) will be returned.

* currently, if domain will be requested to be deleted and that domain has subordinate hosts assigned, they will also get deleted, without providing any notice to the user issuing the command.


### Response Structure
As stated in the RFC:

```
   When a <delete> command has been processed successfully, a server
   MUST respond with an EPP response with no <resData> element.

   Example <delete> response:

   <?xml version="1.0" encoding="UTF-8" standalone="no"?>
   <epp xmlns="urn:ietf:params:xml:ns:epp-1.0">
     <response>
       <result code="1000">
         <msg>Command completed successfully</msg>
       </result>
       <trID>
         <clTRID>ABC-12345</clTRID>
         <svTRID>54321-XYZ</svTRID>
       </trID>
     </response>
   </epp>

   An EPP error response MUST be returned if a <delete> command cannot
   be processed for any reason.
```

### Examples of valid requests

**deletion of domain which can be deleted**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/delete/delete_domain.xml)

    In this case we are sending ``<domain:delete>`` command which will try to delete given domain

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/delete/delete_domain_response.xml)

    After successfully processing the command, the server will respond with result code of ``1000`` and domain will be deleted from the registry.

**deletion of domain for which user does not have permissions to do so**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/delete/delete_nonsponsoring_client.xml)

    In this case we are sending ``<domain:delete>`` command, when the user is sending this command it is not the sponsoring client of this given domain.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/delete/delete_nonsponsoring_client_response.xml)

    Server rejects this request, returning result code **``2201``** (**``authorization error``**)


**deletion of a non-existing domain**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/delete/delete_nonexisting_domain.xml)

    In this case we are sending ``<domain:delete>`` command, but the domain doesn't exist in the registry.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/delete/delete_nonexisting_domain_response.xml)

    Server fails this request, returning result code **``2303``** (**``object does not exist``**)

**deletion of a domain in an invalid tld**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/delete/delete_domain_invalid_zone.xml)

    In this case we are sending ``<domain:delete>`` command, but the ``tld`` is not supported by this registry.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/delete/delete_domain_invalid_zone_response.xml)

    Server fails this request, returning result code **``2003``** (**``required parameter missing; invalid zone``**)



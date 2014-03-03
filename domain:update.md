``<domain:update>`` transformation command has been implemented based on [RFC 5731, Section 3.2.5](http://tools.ietf.org/html/rfc5731#section-3.2.5)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/domain/update)


===

### Request Structure

```
   The EPP <update> command provides a transform operation that allows a
   client to modify the attributes of a domain object.  In addition to
   the standard EPP command elements, the <update> command MUST contain
   a <domain:update> element that identifies the domain namespace.  The
   <domain:update> element contains the following child elements:

   -  A <domain:name> element that contains the fully qualified name of
      the domain object to be updated.

   -  An OPTIONAL <domain:add> element that contains attribute values to
      be added to the object.

   -  An OPTIONAL <domain:rem> element that contains attribute values to
      be removed from the object.

   -  An OPTIONAL <domain:chg> element that contains object attribute
      values to be changed.

   At least one <domain:add>, <domain:rem>, or <domain:chg> element MUST
   be provided if the command is not being extended.  All of these
   elements MAY be omitted if an <update> extension is present.  The
   <domain:add> and <domain:rem> elements contain the following child
   elements:

   -  An OPTIONAL <domain:ns> element that contains the fully qualified
      names of the delegated host objects or host attributes (name
      servers) associated with the domain object to provide resolution
      services for the domain; see Section 1.1 for a description of the
      elements used to specify host objects or host attributes.  A host
      object MUST be known to the server before the host object can be
      associated with a domain object.  If host attributes are used to
      specify name servers, note that IP address elements are not needed
      to identify a name server that is being removed.  IP address
      elements can safely be absent or ignored in this situation.

   -  Zero or more <domain:contact> elements that contain the
      identifiers for contact objects to be associated with or removed
      from the domain object.  Contact object identifiers MUST be known
      to the server before the contact object can be associated with the
      domain object.

   -  Zero or more <domain:status> elements that contain status values
      to be applied to or removed from the object.  When specifying a
      value to be removed, only the attribute value is significant;
      element text is not required to match a value for removal.

   A <domain:chg> element contains the following child elements:

   -  A <domain:registrant> element that contains the identifier for the
      human or organizational social information (contact) object to be
      associated with the domain object as the object registrant.  This
      object identifier MUST be known to the server before the contact
      object can be associated with the domain object. (...)

   -  A <domain:authInfo> element that contains authorization
      information associated with the domain object.  This mapping
      includes a password-based authentication mechanism, but the schema
      allows new mechanisms to be defined in new schemas.  A <domain:
      null> element can be used within the <domain:authInfo> element to
      remove authorization information.

```

**Points Of Interest**:

* If removing an existing host, which is not assigned to given domain, command will do nothing and return the response stating that it had finished successfully (as the end result will be exactly as requested: given host will not be assigned to a domain).

* RFC states, that if blank domain registrant will be given, it can be used to remove registrant information from a domain - this is a difference from our implementation as  **we do not allow removal (through ``<domain:chg>``) of domain registrant**.

### Response Structure
As stated in the RFC:

```
   When an <update> command has been processed successfully, a server
   MUST respond with an EPP response with no <resData> element.

   Example <update> response:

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

   An EPP error response MUST be returned if an <update> command cannot
   be processed for any reason.
```

### Examples of valid requests

**addition of domain details.**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/update/update_add_ns_status_contact.xml)

    In this case we are sending ``<domain:update>`` command which will:

    * add new technical contact
    * update the status of the domain
    * add an already existing nameserver to the list of nameservers for this domain

    Each of those changes can be done separately, they are included in here mostly to show that they can be mixed.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/update/update_add_ns_status_contact_response.xml)

    After successfully processing the command, server had responded with result code of ``1000`` (each of the changes was applied to the domain in question)

**removal of domain details.**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/update/update_rem_ns_status_contact.xml)

    In this case we are sending ``<domain:update>`` command which will:

    * remove technical contact
    * remove one of the statuses of the domain
    * remove one of the name servers.

    Each of those changes can be done separately, they are included in here mostly to show that those changes can be mixed.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/update/update_rem_ns_status_contact_response.xml)

    After successfully processing the command, server had responded with result code of ``1000`` (each of the changes was applied to the domain in question)


**change of domain registrant**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/update/update_chg_changing_registrant.xml)

    In this case we are sending ``<domain:update>`` command which will change the currently assigned registrant to a domain


* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/update/update_chg_changing_registrant_response.xml)

    After successfully processing the command, server had responded with result code of ``1000`` (each of the changes was applied to the domain in question)

**addition of nameserver and removal of status**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/update/update_add_ns_remove_status.xml)

    In this case we are sending ``<domain:update>`` command which will:

    * assign new nameserver to given domain
    * remove a status of ``clientUpdateProhibited`` from the domain


* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/update/update_add_ns_remove_status_response.xml)

    After successfully processing the command, server had responded with result code of ``1000`` (each of the changes was applied to the domain in question)


**addition of non-existing nameserver**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/update/update_add_nonexisting_ns.xml)

    In this case we are sending ``<domain:update>`` command which will try to add new nameserver to given domain, but the nameserver is not known to the registry.

    **Please note** that the same logic (result) will be applied when user is trying to remove a server which is not known to the registry.


* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/update/update_add_nonexisting_ns_response.xml)

    Server can not proceed with given command as given nameserver is not known to the registry. In this case, it's returning result code of **``2303``** (**``object does not exist``**).

**addition of non-existing contact**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/update/update_add_nonexisting_contact.xml)

    In this case we are sending ``<domain:update>`` command which will try to add a new contact to a given domain, but this contact does not exist in the registry.

    **Please note** that the same logic (result) will be applied when user is trying to remove a contact which is not known to the registry.


* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/update/update_add_nonexisting_contact_response.xml)

    Server can not proceed with given command as given contact is not known to the registry. In this case, it's returning result code of **``2303``** (**``object does not exist``**).


**addition of invalid contact type**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/update/update_add_invalid_contact_type.xml)

    In this case we are sending ``<domain:update>`` command which will try to add a new contact to a given  domain, but this time, the contact type of that object is invalid.

    **Please note** that the same logic (result) will be applied when a user is trying to remove a contact with invalid contact type.


* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/update/update_add_invalid_contact_type_response.xml)

    Server can not proceed with given command when the given nameserver is not known to the registry. In this case, it's returning result code of **``2004``** (**``parameter value range error``**).


All below information is based on Extensible Provisioning Protocol (EPP) Host Mapping RFC which can be found at http://tools.ietf.org/html/rfc5732

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/host).

===



### Relationship of Host Objects and Domain Objects



See below extract from the RFC which details  

```
This document assumes that host name objects have a subordinate
relationship to a superordinate domain name object.  For example,
host name "ns1.example.com" has a subordinate relationship to domain
name "example.com".  EPP actions (such as object transfers) that do
not preserve this relationship MUST be explicitly disallowed.
   
A host name object can be created in a repository for which no
superordinate domain name object exists.  For example, host name
"ns1.example.com" can be created in the ".example" repository so that
DNS domains in ".example" can be delegated to the host.  Such hosts
are described as "external" hosts in this specification since the
name of the host does not belong to the namespace of the repository
in which the host is being used for delegation purposes.
  
Whether a host is external or internal relates to the repository in
which the host is being used for delegation purposes.  An internal
host is subordinate if the name of the host belongs to the domain
within the repository in which the host is being used for delegation
purposes.  For example, host ns1.example1.com is a subordinate host
of domain example1.com, but it is not a subordinate host of domain
example2.com. ns1.example1.com can be used as a name server for
example2.com.  In this case, ns1.example1.com MUST be treated as an
internal host, subject to the rules governing operations on
subordinate hosts within the same repository.
```



### Host Names



Host names must confirm to the standards outlined in RFC1123 (& RFC952), which state the following:

* Host software must handle host names of up to 63 characters and should handle host names of up to 255 characters. (characters drawn from the alphabet A-Z, digits 0-9, minus sign -, and period .)
* The first character must be an alpha character.
* Whenever a user inputs the identity of an Internet host, it should be possible to enter either 
    1) a host domain name or 
    2) an IP address in dotted-decimal ("#.#.#.#") form. 
The host should check the string syntactically for a dotted-decimal number before looking it up in the Domain Name System.
* No blank or space characters are permitted as part of a name. 
* No distinction is made between upper and lower case. 
* Single character names or nicknames are not allowed
* The last character must not be a minus sign or period.

### Status Values

Host Status Values are explained in the exert from RFC5372 below:

```
   A host object MUST always have at least one associated status value.
   Status values MAY be set only by the client that sponsors a host
   object and by the server on which the object resides.  A client can
   change the status of a host object using the EPP <update> command.
   Each status value MAY be accompanied by a string of human-readable
   text that describes the rationale for the status applied to the
   object.

   A client MUST NOT alter status values set by the server.  A server
   MAY alter or override status values set by a client, subject to local
   server policies.  The status of an object MAY change as a result of
   either a client-initiated transform command or an action performed by
   a server operator.

   Status values that can be added or removed by a client are prefixed
   with "client".  Corresponding status values that can be added or
   removed by a server are prefixed with "server".  Status values that
   do not begin with either "client" or "server" are server-managed
```



#### Status Value descriptions: 



*  **clientDeleteProhibited, serverDeleteProhibited**

Prevents users/servers deleting a host, any attempt to delete the host by the server and/or client should be rejected. examples of uses below. 

```

* Setting during a CREATE command

</create>
 <host:create
  xmlns:host="urn:ietf:params:xml:ns:host-1.0">
   <host:name>ns1.example.com</host:name>
   <host:addr ip="v4">192.0.2.2</host:addr>
   <host:status s="clientDeleteProhibited"/> 
</host:create>

* Setting during an UPDATE command

       <update>
         <host:update
          xmlns:host="urn:ietf:params:xml:ns:host-1.0">
           <host:name>ns1.example.com</host:name>
           <host:add>
             <host:addr ip="v4">192.0.2.22</host:addr>
             <host:status s="server DeleteProhibited"/>
           </host:add>
         </host:update>
      </update>

* When either is set for a given host the following should return when the INFO command is run.

<host:status s="clientDeleteProhibited"/> and/or <host:status s="clientDeleteProhibited"/>

```

* **clientUpdateProhibited, serverUpdateProhibited**

Prevents users/servers updateing a host, any attempt to update the given host by the server and/or client should be rejected. Examples of uses below. 

```

* Setting during a CREATE command

</create>
 <host:create
  xmlns:host="urn:ietf:params:xml:ns:host-1.0">
   <host:name>ns1.example.com</host:name>
   <host:addr ip="v4">192.0.2.2</host:addr>
   <host:status s="severUpdateProhibited"/> 
</host:create>

* Setting during an UPDATE command

       <update>
         <host:update
          xmlns:host="urn:ietf:params:xml:ns:host-1.0">
           <host:name>ns1.example.com</host:name>
           <host:add>
             <host:addr ip="v4">192.0.2.22</host:addr>
             <host:status s="clientUpdateProhibited"/>
           </host:add>
         </host:update>
      </update>

* When either is set for a given host the following should return when the INFO command is run.

<host:status s="clientUpdateProhibited"/> and/or <host:status s="clientUpdateProhibited"/>

```

* **linked**

The host object has at least one active association with another object, such as a domain object. Servers SHOULD provide services to determine existing object associations. Linked may be combined with any other status. A host name object SHOULD NOT be deleted if the host object is associated with any other object, the command should be rejected.

```
* Setting during a CREATE command

</create>
 <host:create
  xmlns:host="urn:ietf:params:xml:ns:host-1.0">
   <host:name>ns1.example.com</host:name>
   <host:addr ip="v4">192.0.2.2</host:addr>
   <host:status s="linked"/>
</host:create>

* Setting during an UPDATE command

       <update>
         <host:update
          xmlns:host="urn:ietf:params:xml:ns:host-1.0">
           <host:name>ns1.example.com</host:name>
           <host:add>
             <host:addr ip="v4">192.0.2.22</host:addr>
             <host:status s="linked"/>
           </host:add>
         </host:update>
      </update>

* When linked is set for a given host the following should return when the INFO command is run.

<host:status s="linked'/>

```

* **ok**

This is the normal status value for an object that has no pending operations or prohibitions.  This value is set and removed by the server as other status values are added or removed. "ok" status MAY only be combined with "linked" status.

```
* Setting during a CREATE command

</create>
 <host:create
  xmlns:host="urn:ietf:params:xml:ns:host-1.0">
   <host:name>ns1.example.com</host:name>
   <host:addr ip="v4">192.0.2.2</host:addr>
   <host:status s="ok"/>
</host:create>

* Setting during an UPDATE command

       <update>
         <host:update
          xmlns:host="urn:ietf:params:xml:ns:host-1.0">
           <host:name>ns1.example.com</host:name>
           <host:add>
             <host:addr ip="v4">192.0.2.22</host:addr>
             <host:status s="ok"/>
           </host:add>
         </host:update>
      </update>

* When ok is set for a given host the following should return when the INFO command is run.

<host:status s="ok'/>

```

- **pendingCreate, pendingDelete, pendingTransfer & pendingUpdate**

**Transfer semantics do not directly apply to host objects, so there is no mapping defined for the EPP <transfer> query command or EPP <transfer> command. Host objects are subordinate to an existing superordinate domain object and, as such, they are subject to transfer when a domain object is transferred.**

The following stipulations apply to the pendingCreate, pendingDelete, pendingTransfer & pendingUpdate status values. 

* "pendingDelete" status MUST NOT be combined with either "clientDeleteProhibited" or "serverDeleteProhibited" status.
* "pendingUpdate" status MUST NOT be combined with either "clientUpdateProhibited" or "serverUpdateProhibited" status.
* The pendingCreate, pendingDelete, pendingTransfer, and pendingUpdate status values MUST NOT be combined with each other.

The need for these status values is explained in the extract below from RFC5732

```

   A transform command has been processed for the object (or in the
   case of a <transfer> command, for the host object’s superordinate
   domain object), but the action has not been completed by the
   server.  Server operators can delay action completion for a
   variety of reasons, such as to allow for human review or third-
   party action.  A transform command that is processed, but whose
   requested action is pending, is noted with response code 1001.

   When the requested action has been completed, the pendingCreate,
   pendingDelete, pendingTransfer, or pendingUpdate status value MUST be
   removed.  All clients involved in the transaction MUST be notified
   using a service message that the action has been completed and that
   the status of the object has changed.

```

### IP Addresses

There is no limit on the amount of properly formatted IPv4/IPv6 addresses that can be added to a host using the CREATE and UPDATE commands. The syntax of which is specified in [RFC0791]/[RFC4291]. Practical considerations for publishing IPv6 address information in zone files are documented in [RFC2874] and [RFC3596]. If an IP has been allocated for public use by IANA it may be rejected. When a host object is provisioned for use as a DNS name server, IP addresses SHOULD be required only as needed to generate DNS glue records.

```
* Setting IP during a CREATE command

</create>
 <host:create
  xmlns:host="urn:ietf:params:xml:ns:host-1.0">
   <host:name>ns1.example.com</host:name>
             <host:addr ip="v4">192.0.2.29</host:addr>
             <host:addr ip="v6">1080:0:0:0:8:800:200C:417A</host:addr>
</host:create>

* Setting IP during an UPDATE command

       <update>
         <host:update
          xmlns:host="urn:ietf:params:xml:ns:host-1.0">
           <host:name>ns1.example.com</host:name>
           <host:add>
             <host:addr ip="v4">192.0.2.29</host:addr>
             <host:addr ip="v6">1080:0:0:0:8:800:200C:417A</host:addr>
           </host:add>
         </host:update>
      </update>

```









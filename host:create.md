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

As stated in the RFC:
```
In addition to the standard EPP command elements, the <create> command
MUST contain a <host:create> element that identifies the host namespace. 
The <host:create> element contains the following child elements:

-  A <host:name> element that contains the fully qualified name of
   the host object to be created.

-  Zero or more <host:addr> elements that contain the IP addresses to
   be associated with the host.  Each element MAY contain an "ip"
   attribute to identify the IP address format.  Attribute value "v4"
   is used to note IPv4 address format.  Attribute value "v6" is used
   to note IPv6 address format.  If the "ip" attribute is not
   specified, "v4" is the default attribute value.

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
```

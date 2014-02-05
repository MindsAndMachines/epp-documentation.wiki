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
In addition to the standard EPP command elements, the <info> command MUST contain a <host:info> element that identifies the host namespace. The <host:info> element contains the following child elements:

   *  A <host:name> element that contains the fully qualified name of
      the host object for which information is requested.
```


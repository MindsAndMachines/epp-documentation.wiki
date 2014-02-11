Internationalized Domain Names EPP ``<info>`` extension has been implemented base on [[drag-obispo-epp-idn-04](http://tools.ietf.org/html/draft-obispo-epp-idn-04), Section 3.1.1]

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/extensions/idn/info).

=== 

Quoting the previously mentioned Draft:

```
This extension does not add any elements to the EPP <info> command,
but does include elements in the response, when the extension has
been selected during a <login> command.
```

### Request Structure

The request is no different from the normal ``<domain:info>`` request. Being the only difference that the domain name must be an IDN.

``<domain:name>xn--espaol-zwa.example.com</domain:name>``

### Response Structure

When the info command has been processed successfully, and the domain name is an IDN, the server must include in the ``<extension>`` section of the EPP response an ``<idn:data>`` containing:

* ``<idn:table>`` containing the IDN table identifier.
* ``<idn:uname>`` element containing the domain name in Unicode NFC form.

### Valid examples

### Invalid examples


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

The request is no different from the normal ``<domain:info>`` request. Being the only difference that the domain name must be an IDN in its ACE-encoded form (ASCII compatible encoding).

``<domain:name>xn--espaol-zwa.example.com</domain:name>``

### Response Structure

When the info command has been processed successfully, and the domain name is an IDN in its ACE-encoded form (ASCII compatible encoding), the server must include in the ``<extension>`` section of the EPP response an ``<idn:data>`` containing:

* ``<idn:table>`` containing the IDN table identifier.
* ``<idn:uname>`` element containing the domain name in Unicode NFC form.

### Valid examples

**Domain name ACE-Encoded**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/idn/info/idn-info-request.xml)

    Regular ``<domain:info>`` request, in which the domain name is ACE-Encoded (ASCII compatible encoding).

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/idn/info/idn-info-response.xml)
 
    After successfully processing the request, the server detects that the domain name is an IDN because it checks the domain name starts with "xn--". And, as the server supports the IDN extension, it will include in the ``<response>`` the idn extension.

    Inside the extension element, it will include an ``<idn:data>`` with IDN info.

    ```
    <extension>
      <idn:data xmlns:idn='urn:ietf:params:xml:ns:idn-1.0'>
        <idn:table>jp</idn:table>
        <idn:uname>亨亨.魚</idn:uname>
      </idn:data>
    </extension>
    ```

### Invalid examples

**Domain name Unicode form**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/idn/info/invalid-no-ACE-encoded-domain-name-request.xml)

    Regular ``<domain:info>`` request, in which the domain name is Unicode encoded.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/idn/info/invalid-no-ACE-encoded-domain-name-response.xml)

    The server process the request and as the top level domain name is known in the server side as its ACE-encoded form. It won't be able to find it, and therefore the response will be ``2005 (Parameter value syntax error; invalid zone)``
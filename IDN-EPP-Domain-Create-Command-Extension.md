Internationalized Domain Names EPP ``<create>`` extension has been implemented base on [[drag-obispo-epp-idn-04](http://tools.ietf.org/html/draft-obispo-epp-idn-04), Section 3.2.1]

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/extensions/idn/create).

=== 

Quoting the previously mentioned Draft:

```
This extension defines additional elements for the EPP <create>
command.
```

### Request Structure

If the domain name is an IDN, the EPP command MUST contain an ``<extension>`` element, which MUST contain a child ``<idn:data>`` containing:

* ``<idn:table>`` containing the IDN table identifier as provided by the server.
* OPTIONAL ``<idn:uname>`` element that contains the domain name to be registered in Unicode NFC.

### Response Structure

There are no elements added to the create response.

However, quoting the Draft:

```
The server MUST validate the name using the procedure described in
section 4.2 of [RFC5891].

If the validation of the IDN name failed because it contained a code
point not available in the specified IDN table, the server MUST
return an EPP error 2306.

In the specific case that the <domain:name> provided did not map to
the provided <idn:uname>, the server MUST respond with an EPP error
2005.
```

### Valid examples

**Domain create IDN request**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/idn/create/create-idn-request.xml)

    Request sent for an IDN domain, in which we include the ACE-encoded form in the ``<domain:name>`` element and the Unicode NFC form inside the ``<idn:data>``. The ``<idn:table>`` is jp (Japanese).

    Domain name: ``<domain:name>xn--wgv71a.xn--wm6a</domain:name>``

    IDN Data:
    ```
    <extension>
      <idn:data xmlns:idn='urn:ietf:params:xml:ns:idn-1.0'>
        <idn:table>jp</idn:table>
        <idn:uname>日本.魚</idn:uname>
      </idn:data>
    </extension>
    ```

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/idn/create/create-idn-response.xml)

    After successfully processing the request, the server responds with a ``1000 (Command completed successfully)`` and it will include in the ``<resData>`` the ACE-encoded form of the domain.

### Invalid examples

**Invalid: IDN domain name but no IDN extension included**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/idn/create/invalid-domain-name-ace-encoded-no-idn-extension-request.xml)

   Request is made for an IDN domain, but no IDN extension is included.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/idn/create/invalid-domain-name-ace-encoded-no-idn-extension-response.xml)

    After processing the request, and checking that the domain name is IDN, server will reject it with the error: ``2001 (Command syntax error; idn domain name without an idn extension data)``, as the IDN extension is nowhere to be found.

**Invalid: U-Name and Domain name don't match**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/idn/create/invalid-uname-domain-name-not-match-request.xml)

    Domain create request for an IDN domain, but the uname is incorrect.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/idn/create/invalid-uname-domain-name-not-match-response.xml)

    After processing the request, the server will reject the request with the error: ``2005 (Parameter value syntax error; uname and domain:name don't match)``

**Invalid: Trying to register an IDN domain belonging to a non IDN zone**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/idn/create/invalid-idn-domain-no-idn-zone-request.xml)

   Request to create an IDN domain which belongs to a zone that doesn't allow IDN domains.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/idn/create/invalid-idn-domain-no-idn-zone-response.xml)

    After processing the request, server will reject it with the error: ``2001 (Command syntax error; not an IDN zone)`` as the domain's zone doesn't allow IDNs.

**Invalid: Domain name includes characters not allowed**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/idn/create/invalid-idn-codepoints-not-allowed-request.xml)

    Request to register an IDN domain which includes Japanese characters, but the idn:table in the request and supported by the domain's zone is polish.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/idn/create/invalid-idn-codepoints-not-allowed-response.xml)

    Server will respond with the error: ``2306 (Parameter value policy error; invalid domain name`` as the japanese characters are not allowed as IDN for that zone.

**Invalid: IDN table not allowed**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/idn/create/invalid-idn-table-for-zone-not-exist-request.xml)

    Trying to register a japanese IDN domain, but the zone only supports ``pl`` IDN table.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/idn/create/invalid-idn-table-for-zone-not-exist-response.xml)

    Server will respond with the error: ``2306 (Parameter value policy error; selected idn:table doesn't exist)``
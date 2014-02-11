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


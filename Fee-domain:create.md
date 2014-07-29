## Overview

``<domain:create>`` for Fee Extension has been implemented based on [draft-brown-epp-fees-02, Section 3.2.1](https://github.com/centralnic/epp-fee-extension/blob/10711ad6d8289f7190505969469551178d02d0f2/draft-brown-epp-fees.txt)

```
3.2.1.  EPP <create> Command

   This extension adds elements to both the EPP <create> command and
   response, when the extension has been selected during a <login>
   command.

   When submitting a <create> command to the server, the client MAY
   include in the <extension> element a <fee:create> element which
   includes the following child elements:

   o  An OPTIONAL <fee:currency> element;

   o  One or more <fee:fee> elements.

   Depending on server policy, the server MAY choose to accept or refuse
   the command depending on whether the currency and fees provided by
   the client agrees with the server's own calculation of the fees.  If
   the server chooses to refuse the command due to incorrect fees, it
   MUST respond with a 2004 "Parameter value range" error.

   When the <create> command has been processed successfully, and the
   client selected the extension when it logged in, and a fee was
   assessed by the server for the transaction, the server MUST include
   in the <extension> section of the EPP response a <fee:creData>
   element that contains the following child elements:

   o  A <fee:currency> element;

   o  One or more <fee:fee> elements;

   o  An OPTIONAL <fee:balance> element;

   o  An OPTIONAL <fee:creditLimit> element.

   If no <fee:creData> element is included in the response, then no fee
   has been assessed by the server for this transaction.
```

## Server Policy

* if `<extension>` element was included in the request, the server will check `<fee:currency>` and `<fee:fee>` elements and will refuse the command, if given values did't match the actual values.

* the sum of the fees in the request must equal the sum of the **TOTAL** fees for an action, even if the full fee will not be taken immediately. As an example, if an application has a phase specific fee of ``20`` and the registration fee for this domain is equal to ``50``, the sum of the fees submitted by the client must be equal to ``70``, even if we're only be charging the ``20`` application fee immediately and the rest when (if) the application will be successfully approved.

## Unsupported Response Elements
`<fee:balance>` and `<fee:creditLimit>` optional response elements are not supported, and will never be returned in the responses.

## Example Requests
Both examples assume that Fee Extension was selected in `<login>` command. Details here ([[Fee login]]).
* [Request with extension](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/create/extension_request.xml)
* [Request without extension](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/create/no_extension_request.xml)

## Example Responses
* [Successful response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/create/successful_response.xml)
* [Example invalid currency response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/create/invalid_currency_response.xml)
* [Example invalid fee response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/create/invalid_fee_response.xml)


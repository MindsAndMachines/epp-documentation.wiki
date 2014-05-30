# **THIS COMMAND HAS NOT BEEN RELEASED YET**

## Overview

``<domain:delete>`` for Fee Extension has been implemented based on [draft-brown-epp-fees-01, Section 4.2.2](http://tools.ietf.org/html/draft-brown-epp-fees-01#section-4.2.2)

```
   This extension does not add any elements to the EPP <delete> command,
   but does include elements in the response, when the extension has
   been selected during the <login> command.

   When the <delete> command has been processed successfully, and the
   client selected the extension when it logged in, the server MAY
   include in the <extension> section of the EPP response a <fee:
   delData> element that contains the following child elements:

   o  A <fee:currency> element containing the currency of the credit.

   o  A <fee:credit> element that contains the credit associated with
      the deletion of the domain.

   If no <fee:delData> element is included in the response, then no
   credit has been assessed by the server for this transaction.
```

If Fee Extension response is to be included, Fee Extension must be selected using [[Fee login]] command.

### Examples
* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/delete/response.xml)
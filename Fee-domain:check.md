## Overview

``<domain:check>`` for Fee Extension has been implemented based on [draft-brown-epp-fees-01, Section 3.1.1](https://github.com/centralnic/epp-fee-extension/blob/e29ac7b785af164315f3577329fe98b9c28e660a/draft-brown-epp-fees.txt)

```
This extension defines additional elements for the EPP <check>
   command.

   The command frame MAY contain an <extension> element which MAY
   contain a <fee:check> element.  The <fee:check> element MUST contain
   at least one <fee:domain> element, with the following child elements:

   o  A <fee:name> element.  The domain name need not correspond to a
      <domain:name> element that appears in the <domain:check> element
      of the main body of the frame.

   o  An OPTIONAL <fee:currency> element;

   o  A <fee:command> element;

   o  An OPTIONAL <fee:period> element.
```

## &lt;fee:command&gt; element
``<fee:command>`` element could be one of the following:
* create (``<fee:command>create</fee:command>``)
* renew (``<fee:command>renew</fee:command>``)
* transfer (``<fee:command>transfer</fee:command>``)
* restore (``<fee:command>restore</fee:command>``)

Additionally ``<fee:command>`` element may contain phase (defined in [[Launch-Phases]]) and subphase attributes, for example:
* ``<fee:command phase="open">transfer</fee:command>``
* ``<fee:command phase="claims" subphase="landrush">create</fee:command>``

## &lt;fee:period&gt; element
``<fee:period>`` element requires ``unit`` attribute. The implementation supports only ``y`` (years) unit attribute. Example:
* ``<fee:period unit="y">2</fee:period>``

``<fee:period>`` element is optional and if it won't be submitted, system will assume the default of **1 year**

## Examples

### One domain check
* [Request (no phase specified)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/one-domain-check-request.xml)
* [Request (phase specified)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/one-domain-check-request-phase-explicitly-specified.xml)
* [Request (phase and sub-phase specified)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/one-domain-check-request-phase-and-subphase-explicitly-specified.xml)
* [Response (successful)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/one-domain-check-response.xml)
* [Response (phase does not exist)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/one-domain-check-response-non-existing-phase.xml)

### Multiple domain check
* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/multiple-domain-check-request.xml) TODO
* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/multiple-domain-check-response.xml) TODO
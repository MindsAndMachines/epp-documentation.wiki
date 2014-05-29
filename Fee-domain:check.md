## Overview

``<domain:check>`` for Fee Extension has been implemented based on [draft-brown-epp-fees-01, Section 4.1.1](http://tools.ietf.org/html/draft-brown-epp-fees-01#section-4.1.1)

```
This extension defines additional elements for the EPP <check>
   command.

   The command frame MAY contain an <extension> element which MAY
   contain one or more child <fee:check> elements with the following
   child elements:

   o  A <domain:name> element that contains a domain name.

   o  A <fee:currency> element that contains the currency the fee is
      charged in.

   o  A <fee:action> element identifying the command.

   o  A <fee:period> element that contains the number of units to be
      added to the registration period of the domain object.
```

## &lt;fee:action&gt; element
``<fee:action>`` element could be one of the following:
* create (``<fee:action>create</fee:action>``)
* renew (``<fee:action>renew</fee:action>``)
* transfer (``<fee:action>transfer</fee:action>``)
* restore (``<fee:action>restore</fee:action>``)

Additionally ``<fee:action>`` element may contain phase (defined in [[Launch-Phases]]) and subphase attributes, for example:
* ``<fee:action phase="open">transfer</fee:action>``
* ``<fee:action phase="claims" subphase="landrush">create</fee:action>``

## &lt;fee:period&gt; element
``<fee:period>`` element requires ``unit`` attribute. The implementation supports only ``y`` (years) unit attribute. Example:
* ``<fee:period unit="y">2</fee:period>``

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
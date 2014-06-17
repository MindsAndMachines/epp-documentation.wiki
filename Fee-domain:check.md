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


## &lt;fee:name&gt; element
``<fee:name>`` element contains the name which will be checked.

## &lt;fee:currency&gt; element
``<fee:currency>`` is an optional element containing the 3 letter code of the currency in which the values need to be outputted.
* there is only one currency available for each TLD, so specifying one which is different from the TLD currency results in error.
* if ``<fee:currency>`` is omitted, default currency assigned for given TLD will be assumed.

## &lt;fee:command&gt; element
``<fee:command>`` element could be one of the following:
* create (``<fee:command>create</fee:command>``)
* renew (``<fee:command>renew</fee:command>``)
* transfer (``<fee:command>transfer</fee:command>``)
* restore (``<fee:command>restore</fee:command>``)

Additionally ``<fee:command>`` element may contain phase (defined in [[Launch-Phases]]) and subphase attributes, for example:
* ``<fee:command phase="open">transfer</fee:command>``
* ``<fee:command phase="claims" subphase="landrush">create</fee:command>``

**NOTE:** If ``<fee:command>`` ``restore`` is used with ``<fee:period>`` set to more than ``1`` year, the response will return error ``2306``. See examples section.

## &lt;fee:period&gt; element
``<fee:period>`` element requires ``unit`` attribute. The implementation supports only ``y`` (years) unit attribute. Example:
* ``<fee:period unit="y">2</fee:period>``

``<fee:period>`` element is optional and if it won't be submitted, system will assume the default of **1 year**

**NOTE:** If ``<fee:command>`` ``restore`` is used with ``<fee:period>`` set to more than ``1`` year, the response will return error ``2306``. See examples section.

## Responses
```
   When the server receives a <check> command that includes the
   extension elements described above, its response MUST contain an
   <extension> element, which MUST contain a child <fee:chkData>
   element.  The <fee:chkData> element MUST contain a <fee:cd> element
   for each <fee:check> element contained in the command.  The <fee:cd>
   MUST contain the following child elements:

   o  A <fee:name> element that contains a domain name which matches the
      name in the corresponding <fee:check> element.

   o  A <fee:currency> element that contains same currency code that
      appeared in the corresponding <fee:check> element.  If no <fee:
      currency> element appeared in the corresponding <fee:check>
      element, then the client's default billing currency should be
      used.

   o  A <fee:command> element that contains same command that appeared
      in the corresponding <fee:check> element.  This element MAY have
      the OPTIONAL "phase" and "subphase" elements, which MUST match the
      same attributes in the corresponding <fee:check> element.

   o  A <fee:period> element that contains same unit that appeared in
      the corresponding <fee:check> element.  If no <fee:period>
      appeared in the corresponding <fee:check> element, then this
      element MUST have a value of 1 year.

   o  One or more <fee:fee> elements.
```

* ``<fee:name>`` element will contain in the response a boolean ``premium`` attribute indicating that given domain name is premium or not.

## Examples

### One domain check
* [Request (no phase specified)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/one-domain-check-request.xml)
* [Request (phase specified)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/one-domain-check-request-phase-explicitly-specified.xml)
* [Request (phase and sub-phase specified)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/one-domain-check-request-phase-and-subphase-explicitly-specified.xml)
* [Response (successful)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/one-domain-check-response.xml)
* [Response (phase does not exist)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/one-domain-check-response-non-existing-phase.xml)
* [Response (restore command with period longer than one year)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/domain-check-restore-command-with-period-longer-than-one-year-response.xml)

### Multiple domain check
* [Request (multiple domains checked)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/multiple-domain-check-requests.xml)
* [Response (multiple domains checked)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/multiple-domain-check-requests-response.xml)
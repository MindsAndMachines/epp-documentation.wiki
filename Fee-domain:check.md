``<domain:check>`` for Fee Extension has been implemented based on [[draft-brown-epp-fees-01, Section 4.1.1](http://tools.ietf.org/html/draft-brown-epp-fees-01#section-4.1.1)]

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
The request must contain ``<fee:action>`` element which could be one of the following:
* create (``<fee:action>create</fee:action>``)
* renew (``<fee:action>renew</fee:action>``)
* transfer (``<fee:action>transfer</fee:action>``)
* restore (``<fee:action>restore</fee:action>``)

Additionally ``<fee:action>`` element may contain phase and subphase (defined in Launch extension) attributes, for example:
* ``<fee:action phase="open">transfer</fee:action>``
* ``<fee:action phase="claims" subphase="landrush">create</fee:action>``

## Examples

### One domain check
* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/one-domain-check-request.xml)
* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/check/one-domain-check-response.xml)

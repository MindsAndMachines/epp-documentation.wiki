Internationalized Domain Name(IDN) mapping extension has been implemented based on the [[draft-obispo-epp-idn-04](http://tools.ietf.org/html/draft-obispo-epp-idn-04)]

As the previously mentioned draft states:

```
This document is written in consideration with the Guidelines for
Extending the Extensible Provisioning Protocol as defined in
[RFC3735].

To comply with the Guidelines for the Implementation of
Internationalized Domain Names [1], it is required to associate each
label to be registered with a single script, as defined by the code
division of the Unicode code chart.  This requirement imposes a
challenge for registries using the EPP protocol, since there is no
such field currently in the domain name mapping to allow for this
information to be exchanged.

In addition, registries intending to comply with the recommendation
of section 4.1 [RFC5891] of the IDNA2008 protocol, which implies the
verification of both the name in ASCII Compatible Encoding and
Unicode form, will be able to do so using this extension.

This extension adds two additional data element to the EPP Domain
Name mapping, to allow for association of a domain name to an IDN
table identifier, and a the domain name in Unicode Normalization Form C 
(NFC [2]).
```

Draft only cover domain query and transformation commands

Regarding Host Internationalized Names, It must always be use the ACE-encoded form. The Unicode NFC form won't be accepted.

### EPP Query Commands

This extension does not add any elements to the EPP ``<check>``, ``<poll>`` or ``<transfer>`` commands or responses.

* [[IDN EPP Domain Info Command Extension]]

### EPP Transform Commands

This extension does not add any elements to the EPP ``<delete>``, ``<renew>``, ``<transfer>`` or ``<update>`` commands or responses.

* [[IDN EPP Domain Create Command Extension]]

``<domain:transfer>`` provides multiple different operations (differentiated by the ``op`` attribute of the ``transfer`` node) which can be done on domain objects. Domain specific rules covering the transfer command are described in [RFC 5731, section 3.2.4](http://tools.ietf.org/html/rfc5731#section-3.2.4), and the overall concept of transferring objects is described in [RFC 5730, 2.9.3.4](http://tools.ietf.org/html/rfc5730#section-2.9.3.4)

To make it easier to understand the logic of ``transfer`` EPP commands, each of the specific operations is described on it's own page:

* [[domain:transfer approve command]]
* [[domain:transfer cancel command]]
* [[domain:transfer query command]]
* [[domain:transfer reject command]]
* [[domain:transfer request command]]

**Points of interest**:
* pending ``<domain:tranfer>`` requests might be automatically rejected or approved by the server, if no action is taken in specified timeframe. This setting is a ``tld`` specific option and is to be decided by the owner of given ``tld``.


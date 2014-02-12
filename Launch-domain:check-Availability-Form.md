Claims Check Form for ``<check>`` command extension has been implemented based on [[draft-tan-epp-launchphase-12, Section 3.1.1](http://tools.ietf.org/html/draft-tan-epp-launchphase-12#section-3.1.2)]

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/extensions/launch/check/).

=== 

Quoting the previously mentioned draft:

```
The Availability Check Form defines additional elements to extend the
EPP <check> command described in the EPP domain name mapping
[RFC5731].  No additional elements are defined for the EPP <check>
response.  This form MUST be identified by setting the <launch:check>
"type" attribute to "avail".

The EPP <check> command is used to determine if an object can be
provisioned within a repository.  Domain names may be made available
only in unique launch phases, whilst remaining unavailable for
concurrent launch phases. 
```

### Request Structure

The command will be extended with the ``<launch:check>`` element, for which the ``type`` attribute will be equal to ``avail``. It should contain the following elements:

*``<launch:phase>`` containing the launch phase to which domain name availability should be determined.

### Response Structure

The response structure won't differ from the normal ``<domain:check>`` response. No new elements are added.

See [[domain:check]] for more info.

### Valid examples



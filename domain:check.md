``<domain:check>`` query command has been implemented based on the [RFC 5731, section 3.1.1](http://tools.ietf.org/html/rfc5731#section-3.1.1)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/domain/check).

===

This is how the ``<check>`` command is being described in the RFC: 
```
The EPP <check> command is used to determine if an object can be
   provisioned within a repository.  It provides a hint that allows a
   client to anticipate the success or failure of provisioning an object
   using the <create> command, as object-provisioning requirements are
   ultimately a matter of server policy.
```

Please note that this command provides just a ***hint***. Due to the nature of how EPP operates, it might be possible that from the time of running ``<domain:check>`` command to the time of running ``<domain:create>``, somebody else might already registered the name, in which case the ``<create>`` command will fail with appropriate error message, stating that the name is already taken.

In addition to the standard EPP elements, ``<check>`` commands need to have:
* One or more ``<domain:name>`` elements that contain the fully qualified names of the domain objects to be queried.

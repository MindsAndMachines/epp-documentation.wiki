Claims Check Form for ``<delete>`` command extension has been implemented based on [[draft-tan-epp-launchphase-12, Section 3.5](http://tools.ietf.org/html/draft-tan-epp-launchphase-12#section-3.5)]

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/extensions/launch/delete/).

=== 

Quoting the previously mentioned Draft:

```
This extension defines additional elements to extend the EPP <delete>
command to be used in conjunction with the domain name mapping.

A client MUST NOT pass the extension on an EPP <delete> command to a
server that does not support launch applications.  A server that does
not support launch applications during its launch phase MUST return
an EPP error result code of 2102 when receiving an EPP <delete>
command with the extension.

Registry policies permitting, clients MAY withdraw an application by
submitting an EPP <delete> command along with a <launch:delete>
element to indicate the application object to be deleted.
```

**NOTE**: Following current server policy, Application object won't be actually deleted when receiving a launch:delete request, however it will be marked as cancelled.

### Request Structure

The ``<launch:delete>`` element contains the following child elements:

* ``<launch:phase>`` The phase during which the application was submitted or is associated with.
* ``<launch:applicationID>`` The application identifier for which the client wishes to delete.

### Response Structure

This extension doesn't define any new elements, so the response will follow the format and structure specified in [[domain:delete]].

### Valid examples
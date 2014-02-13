Claims Check Form for ``<check>`` command extension has been implemented based on [[draft-tan-epp-launchphase-12, Section 3.1.1](http://tools.ietf.org/html/draft-tan-epp-launchphase-12#section-3.4)]

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/extensions/launch/update/).

=== 

Quoting the previously mentioned Draft:

```
This extension defines additional elements to extend the EPP <update>
command to be used in conjunction with the domain name mapping.

A client MUST NOT pass the extension on an EPP <update> command to a
server that does not support launch applications.  A server that does
not support launch applications during its launch phase MUST return
an EPP error result code of 2102 when receiving an EPP <update>
command with the extension.

Registry policies permitting, clients may update an application
object by submitting an EPP <update> command along with a <launch:
update> element to indicate the application object to be updated.
```

### Request Structure

The ``<launch:update>`` element contains the following child elements:

* ``<launch:phase>`` The phase during which the application was submitted or is associated with.
* ``<launch:applicationID>`` The application identifier for which the client wishes to update.

### Response Structure

This extension doesn't define any new elements, so the response will follow the format and structure specified in [[domain:update]].

### Valid Examples

**Update host**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/update/launch-update-hosts-request.xml)

Requesting an update on the ``epptest.claims`` domain associated hosts. As it is an application, we have to include the launch extension, in which we put ``<launch:update>`` command, with phase ``claims`` and ``applicationId`` 1.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/update/launch-update-hosts-response.xml)

After successfully processing the request. Server will respond satisfactory, indicating result code ``1000``. Hosts for application id 1 are updated.

**Unknown application id**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/update/unknown-application-id-request.xml)

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/update/unknown-application-id-response.xml)

**Phase doesn't exist**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/update/launch-phase-doesnt-exist-in-zone-request.xml)

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/update/launch-phase-doesnt-exist-in-zone-response.xml)

**Domain name doesn't match application retrieved by id**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/update/incorrect-domain-name-doesnt-match-application-request.xml)

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/update/incorrect-domain-name-doesnt-match-application-response.xml)

### Invalid Examples

**Invalid: Period phase missing**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/update/period-phase-missing-request.xml)

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/update/period-phase-missing-response.xml)

**Invalid: Incorrect application id format**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/update/invalid-application-id-request.xml)

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/update/invalid-application-id-response.xml)
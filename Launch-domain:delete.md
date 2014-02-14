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

### Valid Examples

**Delete application**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/delete/launch-delete-application-request.xml)

    Request to delete ``epptest.claims`` application. As it is an application, we have to include the launch extension, in which we put ``<launch:delete>`` command, with phase ``claims`` and ``applicationId`` 1.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/delete/launch-delete-application-response.xml)

    After successfully processing the request. Server will respond satisfactory, indicating result code ``1000``. Application will be marked as Cancelled.

**Unknown application id**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/delete/unknown-application-id-request.xml)

    Request to delete an application which doesn't exist.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/delete/unknown-application-id-response.xml)

    As server won't be able to find the application by the id provided, it will reply with an error: ``2005 (Parameter value syntax error; invalid application id)``

**Phase doesn't exist**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/delete/launch-phase-doesnt-exist-in-zone-request.xml)

    Delete request for an application and a phase that doesn't exists.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/delete/launch-phase-doesnt-exist-in-zone-response.xml)

    As the launch phase indicated doesn't exist, it will respond with an error: ``2306 (Parameter value policy error; launch phase does not exist in given zone)``

**Domain name doesn't match application retrieved by id**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/delete/incorrect-domain-name-doesnt-match-application-request.xml)

    Delete request for an application, which it's name doesn't match the domain name stated on the request.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/delete/incorrect-domain-name-doesnt-match-application-response.xml)

    Server will check if the application's name retrieved by the id matches the domain name stated on the request. As they don't match, server will respond with an error: ``2303 (Object does not exist; application with this ID exists, but not with that name)``.

**Application exists, but doesn't belong to the phase stated**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/delete/application-exists-but-not-for-that-phase-request.xml)

    The application request exists, but it belongs to the claims period phase, not to the requested sunrise. Even though, sunrise period exists and its valid.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/delete/application-exists-but-not-for-that-phase-response.xml)

    Server retrieves the application and check the period phase it belongs to, as they both don't match, it will respond with an error: ``2303 (Object does not exist; no application found for given id and launch status)``

**Application is approved, cancelled or rejected**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/delete/application-final-status-request.xml)

    The application object is in a final status (cancelled, approved or rejected), therefore it can't be deleted.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/delete/application-final-status-response.xml)

    Server will reject the request with an error: ``2304 (Object status prohibits operation; Application has a final status and can't be deleted.)``

### Invalid Examples

**Invalid: Period phase missing**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/delete/period-phase-missing-request.xml)

    Delete request with the ``<launch:phase>`` omitted.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/delete/period-phase-missing-response.xml)

    Server won't be able to retrieve the application, as multiple phase may coexist within the same period, therefore he will respond with an error: ``2001 (Command syntax error; phase node contains invalid value)``.

**Invalid: Incorrect application id format**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/delete/invalid-application-id-request.xml)

    The application id must be a number between 0 to 9,223,372,036,854,775,807, any value stated that won't fit that range, will be considered invalid. The application id in this request is "invalid".

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/delete/invalid-application-id-response.xml)

    Server will reject the request with an error: ``2005 (Parameter value syntax error; invalid application id)``.
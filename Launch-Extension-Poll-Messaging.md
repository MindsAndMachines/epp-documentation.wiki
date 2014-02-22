From [RFC 3915, section 2.4](http://tools.ietf.org/html/draft-tan-epp-launchphase-12):

```
A Launch Application MUST and a Launch Registration MAY be handled as
   a domain name of [RFC5731] in "pendingCreate" status, with the launch
   status values defined in Section 2.4.  As a Launch Application or
   Launch Registration transitions between the status values defined in
   Section 2.4, the server SHOULD insert poll messages, per [RFC5730],
   for the applicable intermediate statuses, including the
   "pendingValidation", "validated", "pendingAllocation, and "invalid"
   statuses, using the <domain:infData> element with the <launch:
   infData> extension.  The <domain:infData> element MAY contain non-
   mandatory information, like contact and name server information.
   Also, further extensions that would normally be included in the
   response of a <domain:info> command, per [RFC5731], MAY be included.
   For the final statuses, including the "allocated" and "rejected"
   statuses, the server MUST insert a <domain:panData> poll message, per
   [RFC5731], with the <launch:infData> extension.
```

Only the following cases of when Poll Messages are created are supported:
* Domain Application is rejected
* Domain Application is approved

### Example responses
* [Application approval Poll Message response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/application_approval_poll_message_response.xml)
* [Application rejection Poll Message response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/application_rejection_poll_message_response.xml)

### See also
* [[poll]]
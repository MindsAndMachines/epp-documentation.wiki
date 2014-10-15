From [RFC 5730, section 2.9.2.3](http://tools.ietf.org/html/rfc5730):

```
EPP <poll> Command

   The EPP <poll> command is used to discover and retrieve service
   messages queued by a server for individual clients.  If the message
   queue is not empty, a successful response to a <poll> command MUST
   return the first message from the message queue.  Each response
   returned from the server includes a server-unique message identifier
   that MUST be provided to acknowledge receipt of the message, and a
   counter that indicates the number of messages in the queue.  After a
   message has been received by the client, the client MUST respond to
   the message with an explicit acknowledgement to confirm that the
   message has been received.  A server MUST dequeue the message and
   decrement the queue counter after receiving acknowledgement from the
   client, making the next message in the queue (if any) available for
   retrieval.
```

### The list of cases when Poll Messages are generated
* Domain Application is cancelled ([example response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll/application-cancelled.xml))
* Domain Application is rejected ([example response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll/application-rejected.xml))
* Domain Application is approved ([example response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll/application-approved.xml))
* When TLD credit for a registrar drops below a set threshold (if notification is enabled)
* Once a day balance and credit limit notification (if enabled)
* Transfer request expires (domain owner, transfer requester) ([example response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll/automated-transfer-request-rejection.xml))
* Domain transfer request created (domain owner) ([example response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll/transfer-request-created.xml))
* When TLD credit for a registrar drops below a set threshold (if notification is enabled)
* Domain transfer request created, but renewal was automatically increased to match the minimum for the zone (transfer requester) ([example response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll/transfer-request-created-with-increased-renewal.xml))
* Domain transfer request approved (new domain owner) ([example response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll/transfer-request-approved.xml))
* Domain transfer request approved on behalf of another registrar (former domain owner) ([example response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll/transfer-request-approved-on-behalf.xml))
* Domain transfer request cancelled (domain owner) ([example response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll/transfer-request-cancelled.xml))
* Domain transfer request cancelled on behalf of another registrar (transfer requester) ([example response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll/transfer-request-cancelled-on-behalf.xml))
* Domain transfer request rejected (transfer requester) ([example response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll/transfer-request-rejected.xml))
* Domain transfer request rejected on behalf of another registrar (domain owner) ([example response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll/transfer-request-rejected-on-behalf.xml))

### Example poll 'request' request
* [Poll 'request' request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll_request_request.xml)

### Example poll 'request' responses
* [Poll 'request' response (no messages)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll_request_no_messages_response.xml)
* [Poll 'request' response (with message)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll_request_message_response.xml)

### Example poll 'acknowledgement' request
* [Poll 'acknowledgement' request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll_acknowledgement_request.xml)

### Example poll 'acknowledgement' responses
* [Poll 'acknowledgement' successsful response (no more messages in the queue)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/generic_successful_response.xml)
* [Poll 'acknowledgement' successsful response (messages still in the queue)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/poll_acknogledgement_response_messages_still_in_the_queue.xml)
* [Poll 'acknowledgement' error response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/generic_error_response.xml)

### See also
* [[Response Format]] (for `msgQ` element description)
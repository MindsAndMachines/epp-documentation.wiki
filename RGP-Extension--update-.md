From [RFC 3915, section 4.2.5](http://tools.ietf.org/search/rfc3915):

```
EPP <update> Command

   This extension defines additional elements to extend the EPP <update>
   command and response described in the EPP domain mapping [2] for
   redemption grace period processing.

   The EPP <update> command provides a transform operation that allows a
   client to change the state of a domain object.  The registry grace
   period extension modifies base update processing to support
   redemption of domain names for which a <delete> command has been
   processed, but the name has not yet been purged.
```

### No `<report>` element example

The following request is used to **restore** domain name after it's been deleted (the domain must be in `redemptionPeriod` state). Note, that if the registrar is not a zone administrator, the domain will not be restored immediately, but will go into `pendingRestore` status instead:
* [Restore request (no report)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/rgp/update/rgp_update_restore_request.xml)

From [RFC 3915, section 4.2.5](http://tools.ietf.org/search/rfc3915):

```
When an extended <update> command without a restore report has been
   processed successfully, the EPP response is as described in the EPP
   domain mapping [2] except that an extension element is added to
   describe grace period status as a result of processing the <update>
   command.  The extension element contains a single child element
   (<upData>) that itself contains a single child element (<rgpStatus>)
   that contains a single attribute "s" whose value MUST be
   "pendingRestore" if the <restore> request has been accepted.
```

* [Restore processed successfully (no report) response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/rgp/update/rgp_update_restore_response.xml)

### `<report>` element example

The following request is used to **restore** domain name after it's been deleted (the domain must be in `redemptionPeriod` state). If zone is configured to allow automatic domain restoring, the domain will be restored immediately:

* [Restore request (with report)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/rgp/update/rgp_update_restore_with_report_request.xml)

* [Restore processed successfully (with report) response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/general/generic_successful_response.xml)

Claims Check Form for ``<check>`` command extension has been implemented based on [[draft-tan-epp-launchphase-12, Section 3.1.1](http://tools.ietf.org/html/draft-tan-epp-launchphase-12#section-3.1.1)]

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/extensions/launch/check/claims).

=== 

Quoting the previously mentioned Draft:

```
The Claims Check Form defines a new command called the Claims Check
Command that is used to determine whether or not there are any
matching trademarks, in the specified launch phase, for each domain
name passed in the command.  The availability check information
defined in the EPP domain name mapping [RFC5731] MUST NOT be returned
for the Claims Check Command.  This form is the default form and MAY
be explicitly identified by setting the <launch:check> "type"
attribute to "claims".

Instead of returning whether the domain name is available, the Claims
Check Command will return whether or not at least one matching
trademark exists for the domain name.  If there is at least one
matching trademark that exists for the domain name, a <launch:claimKey>
 element is returned.  The client MAY then use the value of
the <launch:claimKey> element to obtain information needed to
generate the Trademark Claims Notice from Trademark Validator based
on the Validator Identifier (Section 2.2).  The unique notice
identifier of the Trademark Claims Notice MUST be passed in the
<launch:noticeID> element of the extension to the Create Command
(Section 3.3).
```

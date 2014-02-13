Claims Check Form for ``<check>`` command extension has been implemented based on [[draft-tan-epp-launchphase-12, Section 3.1.1](http://tools.ietf.org/html/draft-tan-epp-launchphase-12#section-3.1.1)]

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/extensions/launch/check/).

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

### Request Structure

The ``<domain:name>`` elements in the EPP ``<check>`` command of EPP domain name mapping define the domain names to check for matching trademarks. The ``<launch:check>`` element which identifies the launch namespace, include a type attribute which MUST be "claims" and contains the following child elements:

* ``<launch:phase>`` The launch phase that SHOULD be "claims" 

### Response Structure

The EPP ``<response>`` MUST contain an ``<extension><launch:chkData>`` element that identifies the launch namespace and contains:

* ``<launch:phase>`` The launch phase that SHOULD be "claims".
* 1..n ``<launch:cd>`` elements containing:
    * ``<launch:name>`` containing the fully qualified name of the queried domain name. It also includes an "exists" attribute whose value indicates if a matching trademark exists for the domain name. Being "1" if it exists or "0" if it doesn't.
    * OPTIONAL ``<launch:claimKey>`` containing the claim key that MAY be passed to a third-party trademark validator such as the Trademark Clearinghouse (TMCH) for querying the information needed to generate a Trademark Claims Notice. It MAY include a ``validatorID`` attribute which will contain the Validator Identifier whose value indicates which Trademark Validator to query for the Claims Notice information, being the default if the attribute is not present the ICANN TMCH.

### Valid examples

**Two domain name check requests**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/check/claims-one-exists-other-dont-request.xml)

    Query trying to get the trademark info of two different domains. It adds the launch check extension with only one element ``<launch:phase>`` claims.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/check/claims-one-exists-other-dont-response.xml)

    After successfully processing the request, server will check for both domain names if there is any trademark info for any of those names known to it. It turns out that we do have trademark info for ``testvalidate.claims`` but we don't have it for ``nonexist.claims``.

    So according to the Response structure we will have 2 ``<launch:cd>`` elements, one per each domain check request:

    * For ``testvalidate.claims`` we will have two elements:
        * ``<launch:name>`` with ``exists`` attribute equal to 1
        * ``<launch:claimKey>`` which will contain the claimKey.
    * For ``nonexist.claims`` we will only have ``<launch:name>`` element with ``exists`` attribute equal to 0

### Invalid examples

**``<launch:phase>`` element missing**

* [Request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/check/invalid-claims-phase-missing-request.xml)

    Domain Check with Launch extension in claims form type with no ``<launch:phase>`` element.

* [Response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/check/invalid-claims-phase-missing-response.xml)

    Server will respond with an error: ``2001 (Command syntax error; phase node contains invalid value)``

### Overview

From [RFC 3915, section 3.3](http://tools.ietf.org/html/draft-tan-epp-launchphase-12):
```
EPP <create> Command

   There are four forms of the extension to the EPP <create> command
   that include the Sunrise Create Form (Section 3.3.1), the Claims
   Create Form (Section 3.3.2), the General Create Form (Section 3.3.3),
   and the Mixed Create Form (Section 3.3.4).  The form is dependent on
   the supported launch phases (Section 2.3) as defined below.

   sunrise  The EPP <create> command with the "sunrise" launch phase is
      used to submit a registration with trademark information that can
      be verified by the server with the <domain:name> value.  The
      Sunrise Create Form (Section 3.3.1) is used for the "sunrise"
      launch phase.
   landrush  The EPP <create> command with the "landrush" launch phase
      MAY use the General Create Form (Section 3.3.3) to explicitly
      specify the phase and optionally define the expected type of
      object to create.
   claims  The EPP <create> command with the "claims" launch phase is
      used to pass the information associated with the presentation and
      acceptance of the Claims Notice.  The Claims Create Form
      (Section 3.3.2) is used and the General Create Form
      (Section 3.3.3) MAY be used for the "claims" launch phase.
   open  The EPP <create> command with the "open" launch phase is
      undefined but the form supported is up to server policy.
   custom  The EPP <create> command with the "custom" launch phase is
      undefined but the form supported is up to server policy.
```

### Cases when Launch Extension is required for creating a domain
* when current period's default phase for a zone is not an `open` phase
* when domain requires a token to be registered<br>
[Example domain create (with token) request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/domain_create_with_codeMark_request.xml)<br>
[Example domain create (with token) response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/domain_create_with_codeMark_response.xml)
* when SMD is required (Sunrise phase)
* when Claims Notice ID is required (Claims phase)

### Sunrise Create Form

From [RFC 3915, section 3.3.1](http://tools.ietf.org/html/draft-tan-epp-launchphase-12), (also see [[Mark Validation Models]]):

```
Sunrise Create Form

   The Sunrise Create Form of the extension to the EPP domain name
   mapping [RFC5731] includes the verifiable trademark information that
   the server uses to match against the domain name to authorize the
   domain create.  A server MUST support one of four models in Claim
   Validation Models (Section 2.6) to verify the trademark information
   passed by the client.
```

[Example domain create (with plain SMD) request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/domain_create_with_smd_request.xml)<br>
[Example domain create (with Base64-encoded SMD) request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/domain_create_with_encoded_smd_request.xml)<br>
[Example domain create (with SMD) successful response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/domain_create_with_smd_successful_response.xml)

### Claims Create Form

From [RFC 3915, section 3.3.2](http://tools.ietf.org/html/draft-tan-epp-launchphase-12):

```
Claims Create Form

   The Claims Create Form of the extension to the EPP domain name
   mapping [RFC5731] includes the information related to the
   registrant's acceptance of the Claims Notice for the "claims" launch
   phase.
```

[Example domain create (with Claims notice details) request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/domain_create_with_claims_details_request.xml)<br>
[Example domain create (with Claims notice details) successful response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/domain_create_with_claims_details_response.xml)

### General Create Form

From [RFC 3915, section 3.3.3](http://tools.ietf.org/html/draft-tan-epp-launchphase-12):

```
General Create Form

The General Create Form of the extension to the EPP domain name
   mapping [RFC5731] includes the launch phase and optionally the object
   type to create.  The OPTIONAL "type" attribute defines the expected
   type of object ("application" or "registration") to create.  The
   server SHOULD validate the "type" attribute, when passed, against the
   type of object that will be created.
```
[Example domain create (phase explicitly specified)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/domain_create_with_phase_request.xml)

### Mixed Create Form

From [RFC 3915, section 3.3.4](http://tools.ietf.org/html/draft-tan-epp-launchphase-12):

```
Mixed Create Form

   The Mixed Create Form supports a mix of the create forms, where for
   example the Sunrise Create Form (Section 3.3.1) and the Claims Create
   Form (Section 3.3.2) MAY be supported in a single command by
   including both the verified trademark information and the information
   related to the registrant's acceptance of the Claims Notice.  The
   server MAY support the Mixed Create Form.  The "custom" launch phase
   SHOULD be used when using the Mixed Create Form.
```

[Example mixed form request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/domain_create_mixed_form_request.xml)<br>
[Example mixed form successful response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/domain_create_mixed_form_response.xml)

### Example error responses
* [No matching period phase response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/no_matching_period_phase_response.xml)
* [No token provided response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/domain_create_no_token_failed_response.xml)
* [Invalid token submitted response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/invalid_token_response.xml)
* [Name wasn't released response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/name_wasnt_released_response.xml)
* ['Registration' type expected response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/invalid_domain_create_type_registration_expected_response.xml)
* ['Application' type expected response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/invalid_domain_create_type_application_expected_response.xml)
* [No valid SMD found response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/create/domain_create_with_smd_failed_response.xml)
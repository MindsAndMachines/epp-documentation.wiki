### Overview

From [RFC 3915, section 2.5](http://tools.ietf.org/html/draft-tan-epp-launchphase-12):

```
Mark Validation Models

A server MUST support at least one of the following models for
validating trademark information:

code  Use of a mark code by itself to validate that the mark matches
   the domain name.  This model is supported using the <launch:
   codeMark> element with just the <launch:code> element.
mark  The mark information is passed without any other validation
   element.  The server will use some custom form of validation to
   validate that the mark information is authentic.  This model is
   supported using the <launch:codeMark> element with just the <mark:
   mark> (Section 2.6.2) element.
code with mark:  A code is used along with the mark information by
   the server to validate the mark utilizing an external party.  The
   code represents some form of secret that matches the mark
   information passed.  This model is supported using the <launch:
   codeMark> element that contains both the <launch:code> and the
   <mark:mark> (Section 2.6.2) elements.
signed mark:  The mark information is digitally signed as described
   in the Digital Signature (Section 2.6.3) section.  The digital
   signature can be directly validated by the server using the public
   key of the external party that created the signed mark using its
   private key.  This model is supported using the <smd:signedMark>
   (Section 2.6.3.1) and <smd:encodedSignedMark> (Section 2.6.3.2)
   elements.
```

### Models list
* `code` - this model is supported and it should be used to provide token information.

  * An example domain create request for Claims phase that requires token:<br>
[Domain create request (with token)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/domain_create_with_codeMark_request.xml)

* `mark` - this model is not supported.
* `code with mark` - this model is not supported.
* `signed mark` - this model is supported and it should be used to provide Sunrise phase's SMD information.<br>
SMD information can be submitted using both methods - by using plain `<smd:signedMark>` or Base64-encoded `<smd:encodedSignedMark>`.

  * `<smd:signedMark>` example of domain create request for Sunrise phase that requires SMD:<br>
[Domain create request (with plain SMD)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/domain_create_with_smd_request.xml)<br>
[Domain create with SMD successful response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/domain_create_with_smd_successful_response.xml)<br>
[Domain create with SMD failed response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/domain_create_with_smd_failedd_response.xml)

  * `<smd:encodedSignedMark>` example of domain create request for Sunrise phase that requires SMD:<br>
[Domain create request (with Base64-encoded SMD)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/domain_create_with_encoded_smd_request.xml)

 * `<smd:signedMark>` and `<smd:encodedSignedMark>` example responses:
[Domain create with SMD successful response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/domain_create_with_smd_successful_response.xml)<br>
[Domain create with SMD failed response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/domain_create_with_smd_failedd_response.xml)

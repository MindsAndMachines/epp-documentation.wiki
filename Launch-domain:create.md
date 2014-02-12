### Overview

Launch Extension must be used in the following cases:

* when current period's default phase for a zone is not an `open` phase<br>
[Example domain create (phase explicitly specified)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/domain_create_with_phase_request.xml)

* token is required
  * when a name is on Special Name List and that list requires tokens
  * when a phase is configured to require tokens for all names<br>
[Example domain create (with token) request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/domain_create_with_codeMark_request.xml)

* SMD is required<br>
[Example domain create (with SMD) request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/domain_create_with_encoded_smd_request.xml)

* claims ID is required
  * when a zone is in zone-wide claims period
  * when a name is in standalone claims period

### Error responses
* [No matching period phase response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/no_matching_period_phase_response.xml)
* [No token provided response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/domain_create_no_token_failed_response.xml)
* [Invalid token submitted response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/invalid_token_response.xml)
* [Name wasn't released response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/name_wasnt_released_response.xml)

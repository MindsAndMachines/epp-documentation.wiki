### Overview

Launch Extension must be used in the following cases:

* when current period's default phase for a zone is not an OPEN phase
* token is required
  * when a name is on Special Name List and that list requires tokens
  * when a phase is configured to require tokens for all names

Invalid request example (no extension):
[Response to invalid request (no extension)](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/domain_create_no_token_failed_response.xml)

* SMD is required
* claims ID is required
  * when a zone is in zone-wide claims period
  * when a name is in standalone claims period

### Error responses
* (No matching period phase response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/no_matching_period_phase_response.xml)

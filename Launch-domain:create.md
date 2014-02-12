### Overview

Launch Extension must be used in the following cases:

* when a zone has more than one simultaneously running phase (to distinguish in which phase we want to register a domain)
* token is required
  * when a name is on Special Name List and that list requires tokens
  * when a phase is configured to require tokens for all names
* SMD is required
* claims ID is required
  * when a zone is in zone-wide claims period
  * when a name is in standalone claims period

### Overview

Some commands described in Fee Extension require selecting the extension using [[login]] command.

To select Fee Extension, the following element should be included in the login command.
```
      <svcs>
        <svcExtension>
          <extURI>urn:ietf:params:xml:ns:fee-0.5</extURI>
        </svcExtension>
      </svcs>
```

### Example request
* [Login request with Fee Extension selected](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/fee/login/login_request.xml)
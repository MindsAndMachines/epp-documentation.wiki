### Overview

From [RFC 3915, section 2.4](http://tools.ietf.org/html/draft-tan-epp-launchphase-12):

```
A Launch Application or Launch Registration object MAY have a launch
   status value.  The <launch:status> element is used to convey the
   launch status pertaining to the object, beyond what is specified in
   the object mapping.  A Launch Application or Launch Registration MUST
   set the [RFC5731] "pendingCreate" status if a launch status is
   supported and the launch status is not one of the final statuses,
   including the "allocated" and "rejected" statuses.
```

### Status values

* `pendingValidation`<br>
From [RFC 3915, section 2.4](http://tools.ietf.org/html/draft-tan-epp-launchphase-12):

```
pendingValidation:  The initial state of a newly-created application
   or registration object.  The application or registration requires
   validation, but the validation process has not yet completed.
```

* `validated`<br>
From [RFC 3915, section 2.4](http://tools.ietf.org/html/draft-tan-epp-launchphase-12):


```
validated:  The application or registration meets relevant registry
   rules.
```

* `invalid`<br>
Not supported. If application fails validation, an error message is returned to the client and application is not created.

* `pendingAllocation`<br>
Not supported. If application passes validation, it immediately moves to `allocated` or `rejected` state.

* `allocated`<br>
From [RFC 3915, section 2.4](http://tools.ietf.org/html/draft-tan-epp-launchphase-12):

```
allocated:  The object corresponding to the application or
   registration has been provisioned.  Is a possible end state of an
   application or registration object.
```

* `rejected`<br>
From [RFC 3915, section 2.4](http://tools.ietf.org/html/draft-tan-epp-launchphase-12):

```
rejected:  The application or registration object was not
   provisioned.  Is a possible end state of an application or
   registration object.
```

* `custom`<br>
Not supported.

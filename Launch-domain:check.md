Launch ``<domain:check>`` extension has been implemented based on [[draft-tan-epp-launchphase-12, Section 3.1](http://tools.ietf.org/html/draft-tan-epp-launchphase-12#section-3.1)]

=== 

Quoting the previously mentioned Draft:

```
There are two forms of the extension to the EPP <check> command: the
Claims Check Form (Section 3.1.1) and the Availability Check Form
(Section 3.1.2).  The <launch:check> element "type" attribute defines
the form, with the value of "claims" for the Claims Check Form
(Section 3.1.1) and with the value of "avail" for the Availability
Check Form (Section 3.1.2).  The default value of the "type"
attribute is "claims".  The forms supported by the server is
determined by server policy.  The server MUST return an EPP error
result code of 2307 if it receives a check form that is not
supported.
```

### Check forms

* [[Launch domain:check Claims Form]]
* [[Launch domain:check Availability Form]]
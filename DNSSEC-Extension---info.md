### Description

Quoting the [RFC 5790](http://tools.ietf.org/html/rfc5910#section-5.1.2)

```
   This extension does not add any elements to the EPP <info> command
   described in the EPP domain mapping [RFC5731].  However, additional
   elements are defined for the <info> response.

   When an <info> command has been processed successfully, the EPP
   <resData> element MUST contain child elements as described in the EPP
   domain mapping [RFC5731].  In addition, the EPP <extension> element
   SHOULD contain a child <secDNS:infData> element that identifies the
   extension namespace if the domain object has data associated with
   this extension and based on server policy.  The <secDNS:infData>
   element contains the following child elements:

   -  An OPTIONAL <secDNS:maxSigLife> element that indicates a child's
      preference for the number of seconds after signature generation
      when the parent's signature on the DS information provided by the
      child will expire. maxSigLife is described in Section 3.3.

   -  One or more <secDNS:dsData> elements or <secDNS:keyData> elements,
      but not both, as defined in Section 4.  The <secDNS:dsData>
      elements describe the Delegation Signer (DS) data provided by the
      client for the domain.  The <secDNS:keyData> elements describe the
      key data provided by the client for the domain.  Child elements of
      the <secDNS:dsData> element are described in Section 4.1.  Child
      elements of the <secDNS:keyData> element are described in
      Section 4.2.
```

**Points of interest**:
* we currently do not support ``<secDNS:maxSigLife>`` - in the case when this optional element will be used, server will respond with appriopriate error message.
* there will never be a situation when domain will have only ``DNSKEY`` record assigned. Each time that one happens, server will implicitly generate ``DS`` record for this domain, from the supplied ``DNSKEY`` record.

### Examples of valid requests

**``<domain:info>`` of a domain which has ``DS`` record assigned**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/dnssec/dnssec_info_ds_records.xml)

    In this case we are sending ``<domain:info>`` request, without any extra extensions. The domain which we are checking, has one ``DS`` record assigned.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/dnssec/dnssec_info_ds_records_response.xml)

    After successfully processing the command, server had responded with result code of ``1000``. In the case, the domain being asked for has a ``DS`` record assigned, so this record is being returned in the response.

**``<domain:info>`` of a domain which has ``DS`` and ``DNSKEY`` record assigned**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/dnssec/domain_info_ds_and_dnskey_records.xml)

    In this case we are sending ``<domain:info>`` request, without any extra extensions. The domain which we are checking, has one ``DNSKEY`` record assigned, which generated ``DS`` record when it was being assigned.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/dnssec/domain_info_ds_and_dnskey_records_response.xml)

    After successfully processing the command, server had responded with result code of ``1000``. In the case, the domain being asked for has DNSSEC information assigned against it, so those details are being retuned in the response.



### Description

Quoting the [RFC 5790](http://tools.ietf.org/html/rfc5910#section-5.2.1)

```
   This extension defines additional elements for the EPP <update>
   command described in the EPP domain mapping [RFC5731].  No additional
   elements are defined for the EPP <update> response.

   The EPP <update> command provides a transform operation that allows a
   client to modify the attributes of a domain object.  In addition to
   the EPP command elements described in the EPP domain mapping, the
   command MUST contain an <extension> element, and the <extension>
   element MUST contain a child <secDNS:update> element that identifies
   the extension namespace if the client wants to update the domain
   object with data defined in this extension.  The <secDNS:update>
   element contains a <secDNS:add> element to add security information
   to a delegation, a <secDNS:rem> element to remove security
   information from a delegation, or a <secDNS:chg> element to change
   existing security information.  At least one <secDNS:add>, <secDNS:
   rem>, or <secDNS:chg> element MUST be provided.  The order of the
   <secDNS:rem> and <secDNS:add> elements is significant, where the
   server MUST first remove the existing elements prior to adding the
   new elements.

   The <secDNS:update> element also contains an OPTIONAL "urgent"
   attribute that a client can use to ask the server operator to
   complete and implement the update request with high priority.  This
   attribute accepts boolean values as described in Section 3.2; the
   default value is boolean false.  "High priority" is relative to
   standard server operator policies that are determined using an out-
   of-band mechanism.  A server MUST return an EPP error result code of
   2102 if the "urgent" attribute is specified with a value of boolean
   true and the server does not support it.  A server MUST return an EPP
   error result code of 2306 if the server supports the "urgent"
   attribute and an urgent update (noted with an "urgent" attribute
   value of boolean true) cannot be completed with high priority.

   The <secDNS:update> element contains the following child elements:

   -  An OPTIONAL <secDNS:rem> element that contains a <secDNS:all>
      element, or one or more <secDNS:dsData> or <secDNS:keyData>
      elements that are used to remove security data from a delegation.

      The <secDNS:all> element is used to remove all DS and key data
      with a value of boolean true.  A value of boolean false will do
      nothing.  Removing all DS information can remove the ability of
      the parent to secure the delegation to the child zone.

      The <secDNS:dsData> element is part of the DS Data Interface and
      is used to uniquely define the DS record to be removed, by using
      all four elements -- <secDNS:keyTag>, <secDNS:alg>, <secDNS:
      digestType>, and <secDNS:digest> -- that are guaranteed to be
      unique.

      The <secDNS:keyData> element is part of the Key Data Interface and
      is used to uniquely define the key data to be removed, by using
      all four elements -- <secDNS:flags>, <secDNS:protocol>, <secDNS:
      alg>, and <secDNS:pubKey> -- that are guaranteed to be unique.
      There can be more than one DS record created for each key, so
      removing a key could remove more than one DS record.

   -  An OPTIONAL <secDNS:add> element that is used to add security
      information to an existing set.  The <secDNS:add> element MUST
      contain one or more <secDNS:dsData> or <secDNS:keyData> elements.
      Child elements of the <secDNS:dsData> element are described in
      Section 4.1.  Child elements of the <secDNS:keyData> element are
      described in Section 4.2.

   -  An OPTIONAL <secDNS:chg> element that contains security
      information to be changed.  A <secDNS:chg> element contains the
      following child elements:

      -  An OPTIONAL <secDNS:maxSigLife> element that indicates a
         child's preference for the number of seconds after signature
         generation when the parent's signature on the DS information
         provided by the child will expire. maxSigLife is described in
         Section 3.3.  If the server does not support the <secDNS:
         maxSigLife> element, a 2102 error MUST be returned.

```

**Points of interest**:
* we currently do not support ``<secDNS:maxSigLife>`` - in the case when this optional element will be used, server will respond with result code **``2102``** (**``error, unimplemented option``**
* we currently do not support ``urgent`` attribute - in the case when this optional attribute will be used, server will respond with result code **``2102``** (**``error, unimplemented option``**

### Examples of valid requests

**``<domain:update>`` with removal of ``all`` records**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/dnssec/dnssec_update_rem_all.xml)

    In this case we are sending ``<domain:update>`` request, asking to remove all ``DS`` and ``DNSKEY records associated with given domain.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/dnssec/dnssec_update_rem_all_response.xml)

    After successfully processing the command, server is responding with result code ``1000``.

**``<domain:update>`` with removal of a ``DS`` record**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/dnssec/dnssec_update_rem_ds.xm)

    In this case we are sending ``<domain:update>`` request, asking to remove a specific ``DS`` record.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/dnssec/dnssec_update_rem_ds_response.xm)

    After successfully processing the command, server is responding with result code ``1000``.

    **Pleae note**: even if this record is not assigned to that domain, server will still respond with result code of ``1000``, unless a ``DS`` record with invalid format was passed.

**``<domain:update>`` with removal of ``DNSKEY`` record**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/dnssec/dnssec_update_rem_dnskey.xml)

    In this case we are sending ``<domain:update>`` request, asking to remove ``DNSKEY`` record with specific details.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/dnssec/dnssec_update_rem_dnskey_response.xml)

    After successfully processing the command, server will respond with result code ``1000``.

    **Pleae note**:

    * even if this record is not assigned to that domain, server will still respond with result code of ``1000`` (no action was taken though), unless a ``DNSKEY`` record with invalid format was passed.
    * removal of ``DNSKEY`` record leads to removal of all ``DS`` records which were created from that ``DNSKEY`` record.

**``<domain:update>`` with addition of ``DS`` record**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/dnssec/dnssec_update_add_ds.xml)

    In this case we are sending ``<domain:update>`` request, which will add new DS record to specified domain

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/dnssec/dnssec_update_add_ds_response.xml)

    After successfully processing the command, server will respond with result code ``1000``. Adding the same record twice has no effect and second addition is just ignored.

**``<domain:update>`` with addition of ``DNSKEY`` record**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/dnssec/dnssec_update_add_dnskey.xml)

    In this case we are sending ``<domain:update>`` request, and planning to add ``DNSKEY`` record to a domain.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/dnssec/dnssec_update_add_dnskey_response.xml)

    After successfully processing the command, server will respond with result code ``1000``. Though this is not visible in the respone, two ``DS`` records were created: one hashes with ``SHA1`` and one hashed with ``SHA256``.

**``<domain:update>`` with both addition and removal of ``DNSKEY`` records**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/dnssec/dnssec_update_add_rem_dnskey.xml)

    In this case we are sending ``<domain:update>`` request, trying to both remove one ``DNSKEY`` record and add one.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/dnssec/dnssec_update_add_rem_dnskey_response.xml)

    After successfully processing the command, server will respond with result code ``1000``. Though this is not visible in the respone:

    * all ``DS`` records were also removed for the deleted ``DNSKEY`` records
    * two ``DS`` records were created for new ``DNSKEY`` record: one hashes with ``SHA1`` and one hashed with ``SHA256``.


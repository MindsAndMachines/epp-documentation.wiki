From [RFC 3915, section 4.1.2](http://tools.ietf.org/search/rfc3915):

```
EPP <info> Command

   This extension does not add any elements to the EPP <info> command
   described in the EPP domain mapping [2].  Additional elements are
   defined for the <info> response.

   When an <info> command has been processed successfully, the EPP
   <resData> element MUST contain child elements as described in [2]. In
   addition, the EPP <extension> element MUST contain a child
   <rgp:infData> element that identifies the registry grace period
   namespace and the location of the registry grace period schema.  The
   <rgp:infData> element contains a single <rgp:rgpStatus> element that
   contains a single attribute "s" whose value describes the current
   grace period status of the domain.
```

## Response statuses

### `addPeriod` status

From [RFC 3915, section 3.1](http://tools.ietf.org/search/rfc3915):

```
addPeriod: This grace period is provided after the initial
   registration of a domain name.  If the domain name is deleted by
   the registrar during this period, the registry provides a credit
   to the registrar for the cost of the registration.
```

When domain is created and Grace period or Refund Expiry period is set for a zone, the domain's RGP status will be set to `addPeriod`.<br>
An example response:
* [`addPeriod` info response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/rgp/info/rgp_info_addPeriod_response.xml)

### `renewPeriod` status

From [RFC 3915, section 3.1](http://tools.ietf.org/search/rfc3915):

```
renewPeriod: This grace period is provided after a domain name
   registration period is explicitly extended (renewed) by the
   registrar.  If the domain name is deleted by the registrar during
   this period, the registry provides a credit to the registrar for
   the cost of the renewal.
```

When domain is renewed (which happens also after transferring a domain) and Grace period or Refund Expiry period is set for a zone, the domain's RGP status will be set to `renewPeriod`.<br>
An example response:
* [`renewPeriod` info response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/rgp/info/rgp_info_renewPeriod_response.xml)

### `autoRenewPeriod` status

**Raised defects: DE644, DE645.**

### `transferPeriod` status

From [RFC 3915, section 3.1](http://tools.ietf.org/search/rfc3915):

```
transferPeriod: This grace period is provided after the
   successful transfer of domain name registration sponsorship from
   one registrar to another registrar.  If the domain name is deleted
   by the new sponsoring registrar during this period, the registry
   provides a credit to the registrar for the cost of the transfer.
```

When domain is transferred from one registrar to another and transfer grace period is set for a zone, the domain's status will be set to `transferPeriod`.<br>
An example response:
* [`transferPeriod` info response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/rgp/info/rgp_info_transferPeriod_response.xml)

### `redemptionPeriod` status

From [RFC 3915, section 3.1](http://tools.ietf.org/search/rfc3915):

```
redemptionPeriod: This status value is used to describe a
   domain for which a <delete> command has been received, but the
   domain has not yet been purged because an opportunity exists to
   restore the domain and abort the deletion process.
```

If redemption period is configured for a zone and domain `delete` request has been received, the domain's status will be set to `redemptionPeriod`.<br>
An example response:
* [`transferPeriod` info response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/rgp/info/rgp_info_redemptionPeriod_response.xml)

### See also
* [[Domain info command|domain:info]]

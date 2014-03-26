The ``<contact:create>`` transform command has been implemented based on the [RFC 5733, section 3.2.1](http://tools.ietf.org/search/rfc5733#section-3.2.1).

Contact create requests and responses can be referenced [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/contact/).

===

Quoting, the previously mentioned RFC:
```
   The EPP <create> command provides a transform operation that allows a
   client to create a contact object.  In addition to the standard EPP
   command elements, the <create> command MUST contain a <contact:
   create> element that identifies the contact namespace.
```

Due to the nature of how EPP operates, it might be possible that from the time of writing a ``<contact:create>`` command to the time of running ``<contact:create>``, somebody else might already created the same ``<contact:id>``, in which case the ``<contact:create>`` command will fail with appropriate error message, stating that the ``<contact:id>`` is already taken.


### Request Structure
In addition to the standard EPP elements, the ``<contact:create>`` command must have:
```
   -  A <contact:id> element that contains the desired server-unique
      identifier for the contact to be created.

   -  One or two <contact:postalInfo> elements that contain postal-
      address information.  Two elements are provided so that address
      information can be provided in both internationalized and
      localized forms; a "type" attribute is used to identify the two
      forms.  If an internationalized form (type="int") is provided,
      element content MUST be represented in a subset of UTF-8 that can
      be represented in the 7-bit US-ASCII character set.  If a
      localized form (type="loc") is provided, element content MAY be
      represented in unrestricted UTF-8.  The <contact:postalInfo>
      element contains the following child elements:

      o  A <contact:name> element that contains the name of the
         individual or role represented by the contact.

      o  A <contact:addr> element that contains address information
         associated with the contact.  A <contact:addr> element contains
         the following child elements:
         *  A <contact:city> element that contains the contact's city.
         *  A <contact:cc> element that contains the contact's country
            code.

   -  A <contact:email> element that contains the contact's email
      address.

   -  A <contact:authInfo> element that contains authorization
      information to be associated with the contact object.  This
      mapping includes a password-based authentication mechanism, but
      the schema allows new mechanisms to be defined in new schemas.
```

There are also some **OPTIONAL** ``<contact:create>`` elements that can be included, which are stated in the RFC as:

```
   -  An OPTIONAL <contact:voice> element that contains the contact's
      voice telephone number.

   -  An OPTIONAL <contact:fax> element that contains the contact's
      facsimile telephone number.

   -  An OPTIONAL <contact:disclose> element that allows a client to
      identify elements that require exceptional server-operator
      handling to allow or restrict disclosure to third parties.

   -  An OPTIONAL <contact:org> element that contains the name of the
         organization with which the contact is affiliated.

Within the <contact:addr> elements  

   -  An OPTIONAL <contact:sp> element that contains the contact's
            state or province.

   -  An OPTIONAL <contact:pc> element that contains the contact's
            postal code.

   -  One, two, or three OPTIONAL <contact:street> elements that contain the contact's
            street address.


```

### Response Structure
As stated in the RFC:

```
   When a <create> command has been processed successfully, the EPP
   <resData> element MUST contain a child <contact:creData> element that
   identifies the contact namespace.  
```
The ``<contact:creData>`` element contains the following child elements:
```
   -  A <contact:id> element that contains the server-unique identifier
      for the created contact.

   -  A <contact:crDate> element that contains the date and time of
      contact-object creation.
```

===

### Example of a valid ``<contact:create>`` request

**Valid contact create request to provision a new ``<contact:id>``:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_create.xml)

    In this case we are asking to ``<contact:create>`` a contact with ``<contact:id>`` ``contact_id`` so that a new ``<contact:id>`` can be provisioned.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_create_response.xml)

    The response will contain a result code of ``1000``, in addition to a ``<resData>`` node:
```
    <resData>
      <contact:creData xmlns:contact='urn:ietf:params:xml:ns:contact-1.0' xsi:schemaLocation='urn:ietf:params:xml:ns:contact-1.0 contact-1.0.xsd'>
        <contact:id>new_contact_id</contact:id>
        <contact:crDate>2014-02-04T11:37:26.0783Z</contact:crDate>
      </contact:creData>
    </resData>
```
 
===

### Examples of an invalid ``<contact:create>`` request:

**Requesting a contact create query with a missing required parameter:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_create_invalid.xml)

    In this case we are asking to ``<contact:create>`` a ``<contact:id>`` but with the required parameter ``<contact:id>`` missing.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_create_invalid_response.xml)

    After processing the request, server will respond with a response containing response code ``2003`` and an appropriate message within the <result> node: 
    
```    
        <result code='2003'>
            <msg>Required parameter missing</msg>
        </result>
```


**Requesting a contact create query for a contact that already exists:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_create_duplicate.xml)

    In this case we are asking to ``<contact:create>`` a ``<contact:id>`` ``duplicate_contact_id`` with the required parameter ``<contact:id>`` already provisioned to an existing contact.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_create_duplicate_response.xml)

    After processing the request, the server will respond with a response code ``2302`` and an appropriate message with the <result> node: 
    
```    
        <result code='2302'>
            <msg>Object exists</msg>
        </result>
```
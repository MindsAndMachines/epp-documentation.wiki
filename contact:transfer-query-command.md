``<contact:transfer>`` query command has **NOT** been implemented. Regardless, the following is a description of the command based on the [RFC 5733, section 3.1.3](http://tools.ietf.org/search/rfc5733#section-3.1.3)

Since contact transfer are **NOT** supported, the sample requests and responses provided [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/contact/) are purely based on the previously mentioned [RFC 5733](http://tools.ietf.org/search/rfc5733#section-3.1.3).

===

Quoting, the previously mentioned RFC:
```
The EPP <transfer> command provides a query operation that allows a
   client to determine the real-time status of pending and completed
   transfer requests.  In addition to the standard EPP command elements,
   the <transfer> command MUST contain an "op" attribute with value
   "query", and a <contact:transfer> element that identifies the contact
   namespace.
```

Please note that this command provides just a ***hint***. Due to the nature of how EPP operates, it might be possible that from the time of running ``<contact:transfer>`` command to the time of running ``<contact:create>``, somebody else might already create the id, in which case the ``<create>`` command will fail with appropriate error message, stating that the id is already taken.


### Request Structure
In addition to the standard EPP elements, ``<transfer>`` command must have:
* a ``<contact:id>`` element that contains the server-unique identifier
      of the contact object to be queried.

There is also an OPTIONAL <contact:authInfo> element, which as stated in the RFC:
```
   -  An OPTIONAL <contact:authInfo> element that contains authorization
      information associated with the contact object.  If this element
      is not provided or if the authorization information is invalid,
      server policy determines if the command is rejected or if response
      information will be returned to the client.
```


### Response Structure
As stated in the RFC:

```
When an <info> command has been processed successfully, the EPP
   <resData> element MUST contain a child <contact:infData> element that
   identifies the contact namespace.  The <contact:infData> element
   contains the following child elements:

   -  A <contact:id> element that contains the server-unique identifier
      of the contact object.

   -  A <contact:roid> element that contains the Repository Object
      IDentifier assigned to the contact object when the object was
      created.
```

===

### Example of valid requests

**Requesting information from an existing contact:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_info.xml)

    In this case we are asking to ``<info>`` a contact with id ``contact_id`` so that it's information can be viewed.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_info_response.xml)

    After successfully processing the request, server will respond with a response containing response code ``1000`` and (assuming that contact id exist), a ``<contact:infData>`` node. The ``<contact:infData>`` element
   contains the following child elements: 
    
```   
   -  A <contact:id> element that contains the server-unique identifier
      of the contact object.

   -  A <contact:roid> element that contains the Repository Object
      IDentifier assigned to the contact object when the object was
      created.

   -  One or more <contact:status> elements that describe the status of
      the contact object.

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

      -  A <contact:addr> element that contains address information
         associated with the contact.  A <contact:addr> element contains
         the following child elements:

         -  A <contact:city> element that contains the contact's city.

         -  A <contact:cc> element that contains the contact's country
            code.

      -  A <contact:name> element that contains the name of the
         individual or role represented by the contact.

   -  A <contact:email> element that contains the contact's email
      address.

```
In addition to this there are several OPTIONAL elements that may display. To quote the previously mentioned RFC:

```
      -  An OPTIONAL <contact:org> element that contains the name of the
         organization with which the contact is affiliated.

         -  One, two, or three OPTIONAL <contact:street> elements that
            contain the contact's street address.

         -  An OPTIONAL <contact:sp> element that contains the contact's
            state or province.

         -  An OPTIONAL <contact:pc> element that contains the contact's
            postal code.

   -  An OPTIONAL <contact:voice> element that contains the contact's
      voice telephone number.

   -  An OPTIONAL <contact:fax> element that contains the contact's
      facsimile telephone number.

```
===

### Example of an invalid request

**Requesting information for a contact that does not exist:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_info_invalid.xml)

    In this case we are asking to ``<info>`` a contact with id ``invalid_contact``.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_info_invalid_response.xml)

    After unsuccessfully processing the request, server will respond with a response containing response code ``2303`` and a an appropriate message with the <result> node: 
    
```    
        <result code='2303'>
             <msg>Object does not exist</msg>
        </result>
```
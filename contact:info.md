``<contact:info>`` query command has been implemented based on the [RFC 5733, section 3.1.2](http://tools.ietf.org/search/rfc5733#section-3.1.2)

All EPP command examples referenced from this wiki page are available to be browsed [in the main repository with examples](https://github.com/MindsAndMachines/epp-documentation/tree/master/src/epp/contact/).

===

Quoting, the previously mentioned RFC:
```
   The EPP <info> command is used to retrieve information associated
   with a contact object.  In addition to the standard EPP command
   elements, the <info> command MUST contain a <contact:info> element
   that identifies the contact namespace.
```

Due to the nature of how EPP operates, it might be possible that from the time of writing a ``<contact:info>`` command to the time of running ``<contact:info>``, somebody else might have already deleted the ``<contact:id>`` requested, in which case the ``<contact:info>`` command will fail with an appropriate error message, stating that the ``<contact:id>`` does not exist.

### Request Structure
In addition to the standard EPP elements, ``<contact:info>`` command must have:
```
   -  a <contact:id> element that contains the server-unique identifier
      of the contact object to be queried.
```
``<contact:info>`` also supports the following **optional** child element, which **is supported** by our system:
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
   identifies the contact namespace.
```
The ``<contact:infData>`` element contains the following required child elements:
```
   -  A <contact:id> element that contains the server-unique identifier
      of the contact object.

   -  A <contact:roid> element that contains the Repository Object
      IDentifier assigned to the contact object when the object was
      created.
  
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
In addition to these required child elements there are several **optional** child elements that may display. To quote the previously mentioned RFC:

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

### Example of valid ``<contact:info>`` requests

**Requesting information from an existing contact:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_info.xml)

    In this case we are requesting ``<contact:info>`` about a  contact with id ``contact_id`` so that it's information can be viewed.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_info_response.xml)

    After successfully processing the request, the server will respond with a response code ``1000`` and (assuming that contact id exist), a ``<contact:infData>`` node.

**Requesting information from an existing contact with ``<contact:authInfo>``:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_auth_info.xml)

    In this case we are requesting ``<contact:info>`` about a contact with ``<contact:id>`` ``contact_id`` so that it's information can be viewed.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_auth_info_response.xml)

    After successfully processing the request, the server will respond with a response code ``1000`` and (assuming that ``<contact:id>`` exists), a ``<contact:infData>`` node.

===

### Examples of an invalid ``<contact:info>`` request

**Requesting information for a contact that does not exist:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_info_invalid.xml)

    In this case we are requesting ``<info>`` about a contact with id ``invalid_contact``.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_info_invalid_response.xml)

    After successfully processing the request, the server will respond with a response code ``2303`` and a an appropriate message within the <result> node:
    
```    
        <result code='2303'>
             <msg>Object does not exist</msg>
        </result>
```

**Requesting information for a contact with a required parameter missing from the request:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_info_missing.xml)

    In this case we are requesting ``<info>`` about a contact but our request is missing a required parameter.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_info_missing_response.xml)

    After successfully processing the request, the server will respond with a response code ``2303`` and a an appropriate message with the <result> node: 
    
```    
        <result code='2303'>
            <msg>Object does not exist</msg>
        </result>
```
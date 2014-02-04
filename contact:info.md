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

Please note that this command provides just a ***hint***. Due to the nature of how EPP operates, it might be possible that from the time of running ``<contact:info>`` command to the time of running ``<contact:create>``, somebody else might already create the id, in which case the ``<create>`` command will fail with appropriate error message, stating that the id is already taken.


### Request Structure
In addition to the standard EPP elements, ``<info>`` command must have:
* a <contact:id> element that contains the server-unique identifier
      of the contact object to be queried.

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

### Examples of valid requests

**Requesting information from an existing contact:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_info.xml)

    In this case we are asking to ``<info>`` a contact with id ``contact_id`` so that it's information can be viewed.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/contact_info_response.xml)

    After successfully processing the request, server will respond with a response containing response code ``1000`` and (assuming that contact id exist), a <contact:infData> node: 
    
        ```    
        <contact:infData>
           <contact:id>contact_id</contact:id>
        <contact:roid>9-Minds</contact:roid>
        <contact:status s='ok'>No changes pending</contact:status>
        <contact:status s='linked'>In use by 2 domains</contact:status>
        <contact:postalInfo type='int'>
          <contact:name>TestClient Name</contact:name>
          <contact:addr>
            <contact:street>Street</contact:street>
            <contact:city>City</contact:city>
            <contact:cc>IE</contact:cc>
          </contact:addr>
        </contact:postalInfo>
        <contact:voice>123456789</contact:voice>
        <contact:fax>123123123</contact:fax>
        <contact:email>testcontact+general@no-mail.com</contact:email>
        <contact:clID>dev1</contact:clID>
        <contact:crID>dev1</contact:crID>
        <contact:crDate>2013-08-16T13:34:27.0603Z</contact:crDate>
        <contact:upDate>2014-02-04T08:51:13.0288Z</contact:upDate>
        <contact:upID>dev1</contact:upID>
        <contact:disclose flag='0'>
          <contact:name type='loc'/>
          <contact:name type='int'/>
          <contact:org type='loc'/>
          <contact:org type='int'/>
          <contact:addr type='loc'/>
          <contact:addr type='int'/>
        </contact:disclose>
        </contact:infData>
        ``` 

**Requesting auth information from an existing contact:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_check_single.xml)

    In this case we are asking to ``<check>`` if a contact with id ``contact_id`` is available to be provisioned.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/domain/contact_check_single_response.xml)

    After successfully processing the request, server will respond with a response containing response code ``1000`` and (assuming that contact id was available), a ``<cd>`` node: 
    
        ```    
        <contact:cd>
          <contact:id avail='1'>contact_id</contact:id>
        </contact:cd>
        ``` 
**Checking existence of multiple contacts:**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_check_multiple.xml)

    In this case we are asking to ``<check>`` if two contact ids are available to be provisioned, but:
    
    * ``contact_id`` will not be available
    * ``another_contact_id`` will be available

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/contact/contact_check_multiple_response.xml)

    After successfully processing the request, server will respond with a response containing response code ``1000`` and:

    * if id is available (as with ``another_contact_id``), a ``<contact:cd>`` node with:

        ```    
        <contact:cd>
          <contact:id avail='1'>another_contact_id</contact:id>
        </contact:cd>
        ``` 

        * please note that there is no ``<contact:reason>`` given in this case.

    * if id is not available (as with ``contact_id``), a ``<contact:cd>`` node with:

        ```    
        <contact:cd>
          <contact:id avail='0'>contact_id</contact:id>
        </contact:cd>
        ``` 

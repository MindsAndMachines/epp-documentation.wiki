### Description

Quoting the [Draft TAN Launch Extension Spec](http://tools.ietf.org/html/draft-tan-epp-launchphase-12)

```
   This extension defines additional elements to extend the EPP <info>
   command and response to be used in conjunction with the EPP domain
   name mapping [RFC5731].

   The EPP <info> command is used to retrieve information for a launch
   phase registration or application.  The Application Identifier
   (Section 2.1) returned in the <launch:creData> element of the create
   response (Section 3.3) is used for retrieving information for a
   Launch Application.  A <launch:info> element is sent along with the
   regular <info> domain command.  The <launch:info> element includes an
   **optional** "includeMark" boolean attribute, with a default value of
   "false", to indicate whether or not to include the mark in the
   response.  The <launch:info> element contains the following child
   elements:

   <launch:phase>  The phase during which the application or
       registration was submitted or is associated with.  Server policy
       defines the phases that are supported.
   <launch:applicationID>  **optional** application identifier of the Launch
       Application.
```

**Points of interest:**

* If optional attribute ``includeMark`` is specified, epp response will contain signed mark associated with given application if one is present.


### Response Structure

Quoting the [Draft TAN Launch Extension Spec](http://tools.ietf.org/html/draft-tan-epp-launchphase-12):

```
   If the query was successful, the server replies with a <launch:
   infData> element along with the regular EPP <resData>.  The <launch:
   infData> contains the following child elements:

   <launch:phase>  The phase during which the application was submitted,
       or is associated with, that matches the associated <info> command
       <launch:phase>.
   <launch:applicationID>  OPTIONAL Application Identifier of the Launch
       Application.
   <launch:status>  OPTIONAL status of the Launch Application using one
       of the supported status values (Section 2.4).
   <mark:mark>  Zero or more <mark:mark> (Section 2.6.2) elements.

   Example <info> domain response using the <launch:infData> extension
   with the mark information:

   <?xml version="1.0" encoding="UTF-8" standalone="no"?>
   <epp xmlns="urn:ietf:params:xml:ns:epp-1.0">
     <response>
       <result code="1000">
         <msg>Command completed successfully</msg>
       </result>
       <resData>
         <domain:infData
          xmlns:domain="urn:ietf:params:xml:ns:domain-1.0">
           <domain:name>example.tld</domain:name>
           <domain:roid>EXAMPLE1-REP</domain:roid>
           <domain:status s="pendingCreate"/>
           <domain:registrant>jd1234</domain:registrant>
           <domain:contact type="admin">sh8013</domain:contact>
           <domain:contact type="tech">sh8013</domain:contact>
           <domain:clID>ClientX</domain:clID>
           <domain:crID>ClientY</domain:crID>
           <domain:crDate>2012-04-03T22:00:00.0Z</domain:crDate>
           <domain:authInfo>
             <domain:pw>2fooBAR</domain:pw>
           </domain:authInfo>
         </domain:infData>
       </resData>
       <extension>
         <launch:infData
          xmlns:launch="urn:ietf:params:xml:ns:launch-1.0">
           <launch:phase>sunrise</launch:phase>
             <launch:applicationID>abc123</launch:applicationID>
             <launch:status s="pendingValidation"/>
             <mark:mark
               xmlns:mark="urn:ietf:params:xml:ns:mark-1.0">
                ...
            </mark:mark>
         </launch:infData>
       </extension>
       <trID>
         <clTRID>ABC-12345</clTRID>
         <svTRID>54321-XYZ</svTRID>
       </trID>
     </response>
   </epp>
```

### Examples of valid requests

**``<domain:info>`` with Launch extension asking for ``sunrise`` application, including ``<mark:mark>``**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/info/launch_info_application_with_mark.xml)

    In this case we are sending ``<domain:info>`` request, in which we are asking for details of a launch application with id ``2``, for ``sunrise`` phase, for a name ``testvalidate.sunrise``.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/info/launch_info_application_with_mark_response.xml)

    After successfully processing the command, server had responded with result code of ``1000``. Both standard details about from the ``<domain:info>`` response and details from the extension are being returned. As this application had an associated ``SMD``, ``<mark:mark>`` element was also returned in the response.


**``<domain:info>`` with Launch extension asking for claims application**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/info/launch_info_claims_without_mark.xml)

    In this case we are sending ``<domain:info>`` request, in which we are asking for details of a launch application with id ``2``, for ``claims`` phase, for a name ``testvalidate.claims``.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/info/launch_info_claims_without_mark_response.xml)

    After successfully processing the command, server had responded with result code of ``1000``. Both standard details about from the ``<domain:info>`` response and details from the extension are being returned. ``includeMark`` flag was set to false, so no information about associated ``<mark:mark>`` elements were returned.

### Examples of invalid requests.

**``<domain:info>`` with Launch extension asking for application in invalid phase**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/info/launch_info_invalid_phase.xml)

    In this case we are sending ``<domain:info>`` request, in which we are asking for details of a launch application in a phase which doesn't exist.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/info/launch_info_invalid_phase_response.xml)

    Server is responding with result code **``2005``** (**``parameter value syntax error``**).

**``<domain:info>`` with Launch extension asking for application with ID which doesn't exist**

* [request](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/info/launch_info_invalid_aplication_id.xml)

    In this case we are sending ``<domain:info>`` request, in which we are asking for details of a launch application with ID which doesn't exist.

* [response](https://github.com/MindsAndMachines/epp-documentation/blob/master/src/epp/extensions/launch/info/launch_info_invalid_aplication_id_response.xml)

    Server is responding with result code **``2303``** (**``object does not exist``**).



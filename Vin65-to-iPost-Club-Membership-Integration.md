Vin65 to iPost Club Membership Integration

**1. Introduction**

     1. Overview
            This is an interface to send Club Membership data to iPost. MuleSoft will be responsible to get Club Membership data from Vin65 via SOAP request and send it to iPost API.
    
    2. Description
            This document lists the detailed design for building the integration between Vin65 and iPost for the following processes.

    Club Membership Data
        The Purpose of this interface is to get the Club Membership Data from Vin65 SOAP webservice via MuleSoft and process them to iPost.

    3. Objective and Scope
            The objective of this document is to capture the detailed design specifications for developing an interface to send Club Membership data from Vin65 to iPost. The scope of the interface is to get Club Membership data via Vin65 SOAP webservice and post it to iPost API.


**2. Specification**

    1. Interface Name: Vin65 to iPost Club Membership Integration
    2. Interface Description: The Purpose of this interface is to get the Club Membership Data from Vin65 SOAP webservice via MuleSoft and process them to iPost.
    3. Complexity: Medium
    4. Frequency: TBD
    5. Inputs: MuleSoft will call Vin65 SOAP webservice and get the data and post it to iPost API.
    6. Volume: TBD
    7. Scheduling Constraints: TBD
    8. Direction: TBD
    9. From System: Vin65
    10. To System: iPost
    

**3. Data Integration Flow**
    
    1. The interface will run at a scheduled frequency.
    2. MuleSoft will call Vin65 SOAP webservice by passing the required input request.
    3. In the input request, DateModifiedFrom will be the previous run date.
    4. The previous run date will be saved in Object Store and will be updated for every run.
    5. The response from Vin65 SOAP will be validated.
    6. Valid data will be posted to iPost API.
    7. If any error occurs, it will be handled and notification will be sent to respective teams.

**4. Vin65 and iPost Structures**
        
        WSDL: https://webservices.vin65.com/V300/ClubMembershipService.cfc?wsdl

        Vin65 Input request:

        <soap:Envelope xmlns:soap="https://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="https://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="https://www.w3.org/2001/XMLSchema">
        <soap:Body>
          <SearchClubMemberships>
            <Request>
              <Security>
                <Username>//Your Username//</Username>
                <Password>//Your Password//</Password>
              </Security>
              <WebsiteIDs></WebsiteIDs>
              <ClubMembershipID></ClubMembershipID>
              <AltClubMembershipID></AltClubMembershipID>
              <ClubID></ClubID>
              <AltClubID></AltClubID>
              <ClubName></ClubName>
              <ContactID></ContactID>
              <CurrentMembershipStatus></CurrentMembershipStatus>
              <DateModifiedFrom>2011-01-01T12:21:43</DateModifiedFrom>
              <DateModifiedTo>2011-09-12T12:21:43</DateModifiedTo>
              <MaxRows>100</MaxRows>
              <Page>1</Page>
            </Request>
          </SearchClubMemberships>
        </soap:Body>
        </soap:Envelope>
        
        iPost URL: TBD

        iPost Schema: TBD

**5. Component Design**

        1. Vin65 Instances
            Environment: Prod
            URL: TBD
            UserName: TBD
            Password: TBD

        2. iPost Instances
            Environment: Prod
            URL: TBD
            UserName: TBD
            Password: TBD

**6. Data Mappings**

        Please click on the link to find the mapping details [Club Membership Mapping](https://github.com/poojaryashwin/Test/wiki/Club-Membership-Mapping)

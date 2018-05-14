**# Results Response****
If the search produces results, the search returns a response containing one or more records. The data structure and field definitions are found in section Data Dictionary below.

Results Responses may or may not be billable, according to rules described under Billable Queries above. The results may contain full name, address and phone number data, or only part of these depending on what data are associated with the input parameters in the Yellowpages contact database. For example, a reverse phone search may return a name and address or just a name; a reverse address search may return name and phone or just a name, etc.
The number of results returned is limited based on search results and on the type of query which was requested. All search types by default will return up to 20 results. If more results are needed, the API key can be configured to return additional results, up to 60 for find_business searches and up to 300 for all other search types.

**## No Results Response**
If the search does not produce any results, the search returns a response that specifies no results were found. The default XML format response is described below. See the section on optional JSON output for an illustration of how this might differ if optional JSON output format was requested.

Example, given the following search query for someone with the non-existent last name of "zzzzzz":
https://api.Yellowpages.com/find_person/1.1/?lastname=zzzzzz;api_key=API_KEY

The results response (the elements are described below) should look like the following:
<wp:wp xmlns:wp="http://api.Yellowpages.com/schema/">
  <wp:listings/>
  <wp:meta>
    <wp:recordrange wp:firstrecord="1" wp:lastrecord="0" wp:totalavailable="0"/>
    <wp:apiversion>1.1</wp:apiversion>
    <wp:searchlinks>
      <wp:self wp:linktext="Link to this api call">
        <wp:url>URL_TO_THIS_API_CALL</wp:url>
      </wp:self>
    </wp:searchlinks>
  </wp:meta>
  <wp:result wp:type="success" wp:code="No Data Found" wp:message="The search did not find results" wp:billable="false"/>
</wp:wp>
Note that URL_TO_THIS_API_CALL is the same URL as the original query
Error Response
If the search request contains errors, the search returns a response that specifies where the error occurred. The default XML format response is described below. See the section on optional JSON output for an illustration of how this might differ if optional JSON output format was requested.
For example, given the following search query, which does not include the required street parameter:
https://api.Yellowpages.com/reverse\_address/1.1/?house=12345;city=seattle;state=wa;api_key=API_KEY

The results response (the elements are described below) should look like the following:
<wp:wp xmlns:wp="http://api.Yellowpages.com/schema/">
  <wp:errormessages>
    <wp:message>Missing Input: street</wp:message>
  </wp:errormessages>
  <wp:listings/>
  <wp:meta>
    <wp:recordrange wp:firstrecord="0" wp:lastrecord="0" wp:totalavailable="0"/>
    <wp:apiversion>1.1</wp:apiversion>
    <wp:searchlinks>
      <wp:self wp:linktext="Link to this api call">
        <wp:url>URL_TO_THIS_API_CALL</wp:url>
      </wp:self>
    </wp:searchlinks>
  </wp:meta>
  <wp:result wp:type="error" wp:code="Missing Input" wp:message="One or more input parameters are invalid" wp:billable="false"/>
</wp:wp>
Note that in the above, URL_TO_THIS_API_CALL is the same URL as the original query
 

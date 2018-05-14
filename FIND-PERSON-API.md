


# **Purpose**
Find Person API provides developers the ability to integrate and leverage its People search. The API is accessed via a RESTful interface using simple HTTP GET requests. The Yellowpages.com API will provide XML responses by default. Optionally, the response format can be specified as JSON if desired. 
•	Find Person: search by a person's name and location to find the person’s complete address and phone number.
# **Audience**
•	Developers
-	Newbies
-	Debuggers
-	External Development
# **Use Cases**
-	Find a Person by Name
-	Find a Person by Location
***

-	Find a Person by Phone
-	Find a Person by Address
# **Security** 

# **API Keys**
Yellowpages controls access to the API and data via an API Key. The API keys are the primary data authentication method for your account and are how usage is recorded and reported. 

# **Obtaining an API Key**
You can obtain an API key for our free developer API at https://yellowpages.com/developer/. These developer keys are intended to be used for testing purposes only and will not be valid for your production configuration due to intentional capacity limitations. The developer key also doesn’t have access to our premium data sources.

# **Protecting your API Keys**
Please take appropriate measures to protect access to your API keys as they give access to your paid account and if leaked could cause additional fees to be attributed to your account. The API is provided via HTTP and HTTPS. Some application developers may not be able to use HTTPS so HTTP is provided as an option, however we recommend using HTTPS where possible to prevent third parties from acquiring your API key while in use.
 
# **Find Person Syntax & Parameters**
Finds contact information for a person, based on name and location.
	https://api.Yellowpages.com/find_person/1.1/?parameter_list;api_key=KEYVAL
# **Syntax**
Where parameter_list signifies one or more parameter=value entries separated by semicolons and KEYVAL is the API key value you received when you registered.

#  **Parameters**

***
Parameters can appear in any order. Parameter names are case-sensitive; parameter values case-insensitive. For example "lastname=smith" matches "Smith", but "Lastname=smith" is not a valid parameter assignment, since the parameter name is (all lower case) lastname and not (capitalized) Lastname.

Parameter	Required?	Notes	Example
firstname	no		firstname=robert
lastname	yes	Either lastname or name is requierd	lastname=johnson
name	yes	Full name, an alternative to lastname and firstname	name=robert%20johnson
house	no	The house parameter is the house number	house=400
street	no	The street parameter is the street name, including any directional prefix or suffix	street=maple%20st
city	no		city=seattle
state	no	Usps two-character state	state=wa
zip	no	Will accept 5 digit ZIP or 9 digit ZIP+4	zip=98101
areacode	no		areacode=206
metro	no	Whether to expand the search to the metro area. The default value is 0 (false) which means searches are not expanded to metro area by default.	metro=1




 
Requests
Request Format
Each search request consists of the following parts:
1.	The base URL, https://api.Yellowpages.com or https://yellowpages.com
2.	The search type find_person
3.	The API version, currently 1.1
4.	The search parameters, which is a semicolon separated list of parameter=value entries
5.	The API key parameter with your API key value.
Example:, 
Searching for the person "Mike Smith" in 98101, the request would look like:
	https://api.Yellowpages.com/find_person/1.1/?firstname=mike;lastname=smith;zip=98101;api_key=KEYVAL

NOTE: KEYVAL is your API key value provided by MegaYellowpages.
Request Parameters
All parameters are case sensitive.
| KEY     | Description | Examples |
| ------- | ---- | ---- |
| api_key | API key. REQUIRED | |
| name | Person name as a single parameter | Jane Smith |
| first_name | Person’s first name | Jane |
| middle_name | Could be name or initial | R |
| last_name | Person’s surname | Smith |
| street_line_1 | Number and street name | 2808 Nero Blvd |
| street_line_2 | Apartment or other additional address information | Apt 265 |
| city | City name | Seattle |
| postal_code | 5 or 9 digit US or 6 digit Canadian zip code | 92019 or S3D 3F3 |
| state_code | 2 character state code | WA |
| country_code | ISO Alpha-2 country code | CA or US |
| use_historical | Search person using historical address match | true |
| use_metro | Expand search to metro/suburban area of a given city/state or zip | true |

***

 
# **Responses**
# **Results Response**
If the search produces results, the search returns a response containing one or more records. The data structure and field definitions are found in section Data Dictionary below.

The number of results returned is limited based on search results and on the type of query which was requested. All search types by default will return up to 20 results. If more results are needed, the API key can be configured to return additional results, up to 60 for find_business searches and up to 300 for all other search types.

Results Response is formatted as follows:

| Field     | Type | Description |
| ------- | ---- | ---- |
| id | object | key, type |
| names | array | Name and alias data for this person. The names could include any of the following optional fields: salutation, first_name, middle_name, last_name, suffix |
| age_range | object | start, end  |
| gender | string | Either “Male” or “Female” |
**Request**
```
https://api.whitepages.com/2.2/person.json?name=Drama+Number&city=ashland&state_code=mt&api_key=KEYVAL
```

**Response**
```json
{
  "results": [
    {
      "id": {
        "key": "Person.f9640101-4157-41f5-a48b-86372e9c2acd.Durable",
        "type": "Person"
      },
      "names": [
        {
          "salutation": null,
          "first_name": "Drama",
          "middle_name": null,
          "last_name": "Number",
          "suffix": null,
          "valid_for": null
        }
      ],
      "age_range": {
        "start": 55,
        "end": 59
      },
      "gender": null,
      "locations": [
        {
          "id": {
            "key": "Location.1c6c0b7e-fd4b-4d98-ae4a-9fbdfea3f2a4.Durable",
            "type": "Location"
          },
          "type": "Address",
          "valid_for": null,
          "legal_entities_at": [
            {
              "id": {
                "key": "Person.f9640101-4157-41f5-a48b-86372e9c2acd.Durable",
                "type": "Person"
              },
              "names": [
                {
                  "salutation": null,
                  "first_name": "Drama",
                  "middle_name": null,
                  "last_name": "Number",
                  "suffix": null,
                  "valid_for": null
                }
              ],
              "age_range": {
                "start": 55,
                "end": 59
              },
              "gender": null,
              "locations": null,
              "phones": null
            }
          ],
          "city": "Ashland",
          "postal_code": "59004",
          "zip4": null,
          "state_code": "MT",
          "country_code": "US",
          "is_receiving_mail": true,
          "not_receiving_mail_reason": null,
          "usage": null,
          "delivery_point": null,
          "address_type": null,
          "lat_long": {
            "latitude": 37.27268,
            "longitude": -115.808601,
            "accuracy": "RoofTop"
          },
````
# **Code Samples**
 ##  #**ASP.NET**
##   #**Java Servlet/JSP**
##   #**iOS**
##   #**Android**
# **How-tos**
# **Quick Start Guides**
# **Deprecated Features**
# **New Features**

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


***

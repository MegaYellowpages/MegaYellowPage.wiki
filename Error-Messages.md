**Error Messages**
Error messages are intended to be self explanatory. Here are some of the common error messages.

1. **Invalid or Inactive API key:**KEYVAL - indicates that an invalid KEYVAL has been passed to WPAPI. Since an API_KEY takes about 10 minutes to activate, this can occur on first use of the WPAPI if less than 10 minutes has elapsed between registering for the API_KEY and first attempt at using it. Other common causes include a typo or transposition when entering the KEYVAL.

2. API key is required to use this API - indicates that the api_key parameter was entirely missing from the WPAPI call made.  To correct this error add
	;api_key=KEYVAL
where KEYVAL represents the API registration key you received when registering to the use the WPAPI.

3. Invalid Input Parameter:paramname - indicates that an input parameter was not recognized as a valid name of a parameter. The offending name will be identified as paramname in the message.

4. Missing Input:lastname - indicates that a required input parameter was not supplied. In this example the missing parameter was lastname.

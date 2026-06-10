# Description  

Wraps Gigya server's response.  

## Method Summary  


| Method  | Description  | undefined | 
|:-----|:-----|:-----| 
| GSObject  | getData()  | Returns the response data. Please refer to the REST API reference, for a list of response data structure per method request.\n\nNote: If the request was sent with the format parameter set to \"xml\", the getData() will return null and you should use getResponseText() method instead (see below). We only parse response text into GSObject if the request format is \"json\" which is the default. | 
| integer  | getErrorCode()  | Returns the result code of the operation. Code '0' indicates success, any other number indicates failure. For complete list of server error codes, see the Error Codes table. | 
| string  | getErrorMessage()  | Returns a short textual description of an error, associated with the errorCode, for logging purposes. |  
| string | getLog() | Returns a log of the operation for debugging purpose. The format of the log is:<br><table><tr><th>Language</th><th>Code Snippet</th></tr><tr>    <td>PHP</td><td><pre lang="php">apiMethod=getUserInfo<br>apiKey=2_Y82PzwJ_chSFImHXaIDJClnLyJzmk-VFOa<br>params={"format":"json","uid":"_gid_cZmpLPCjVNRUnm2TH1cwn"}<br>URL= http://socialize.gigya.com/socialize.getUserInfoInformation published on non-SAP site<br>postData=apiKey=2_Y82PzwJ_chSFImHXaIDJClnLyJzmk-VFOa&format=json&nonce=1286812741402&sig=ncffaV3MuuVjTQedxpDF&timestamp=1286812741&uid=_gid_cZmpLPCjVNRUnm2TH1cwn<br>server=web508<br>response={<br>	&nbsp;&nbsp;"errorCode": 403005,<br>&nbsp;&nbsp;"errorMessage": "Unauthorized user",<br>&nbsp;&nbsp;"statusCode": 403,<br>&nbsp;&nbsp;"statusReason": "Forbidden",<br>&nbsp;&nbsp;"callId": "d8b041336e354a789553830705203779"<br>}</pre></td></tr></table> |  
| string | getResponseText() | The raw response data. The raw response data is in JSON format, by default. If the request was sent with the format parameter set to "xml", the raw response data will be in XML format. |  
| integer | getInt(string&nbsp;$key&nbsp;[,&nbsp;integer&nbsp;$defaultValue]) | Type specific methods for retrieving value by key. If the key is not found, and there is no default value, the method throws GSKeyNotFoundException. |  
| long | getLong(string&nbsp;$key&nbsp;[,&nbsp;long $defaultValue]) |    |  
| Boolean | getBool(string&nbsp;$key&nbsp;[,&nbsp;boolean&nbsp;$defaultValue]) |    |  
| string | getString(string&nbsp;$key&nbsp;[,&nbsp;string&nbsp;$defaultValue]) |    |  
| GSObject | getObject(string&nbsp;$key) |    |  
| GSArray | getArray(string&nbsp;$key) |    |  


.

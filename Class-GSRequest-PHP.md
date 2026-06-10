# Description  

This class is used for sending a request to SAP Customer Data Cloud from Gigya Service.  

## Constructor Summary  


| Constructor  | Description | 
|:-----|:-----| 
| GSRequest(string&nbsp;$apiKey,<br>string&nbsp;$secretKey,<br>string&nbsp;$apiMethod,<br>GSObject&nbsp;$params&nbsp;=&nbsp;null,<br>boolean&nbsp;$useHTTPS&nbsp;=&nbsp;false,<br>string $userKey&nbsp;=&nbsp;null)  |  Constructs a request using the following parameters: <ul><li>apiKey - Your Gigya API-Key which can be obtained from the DashboardInformation published on non-SAP site section on Gigya's website (Read more in the Site Selector documentation).</li><li>secretKey - Your Gigya Secret-Key which can be obtained from the DashboardInformation published on non-SAP site section on Gigya's website (Read more in the Site Selector documentation).</li><li>apiMethod - The Gigya API method to call, including namespace. For example: 'socialize.getUserInfo'. Please refer to the REST API reference for the list of available methods.</li><li>params (optional) - A GSObject that contains the parameters for the Gigya API method to call. Please refer to the REST API reference and find in the specific method reference the list of method parameters.</li><li>useHTTPS (optional) - If you wish to send the request to Gigya using HTTPS, set this parameter to TRUE. By default the request is sent using HTTP in SDK versions < 2.16.0.</li><li>userKey (optional) - A key of an admin/application user with extra permissions. If this parameter is provided, then the secretKey parameter is assumed to be the admin user's secret key and not the site's secret key. **Note**: you may pass an OAuth 2.0Information published on non-SAP site access_token instead of passing APIKey+SecretKey. Pass the access_token as the first parameter (instead of APIKey) and null as the second (instead secretKey). Learn more about OAuth 2.0 and how to receive an access_token here</li><li>accessToken - The access token that was earlier obtained in the login process.</li><li>apiMethod - The Gigya API method to call, including namespace. For example: 'socialize.getUserInfo'. Please refer to the REST API reference for the list of available methods.</li></ul> |  


## Method Summary  


| Method  | Description  | undefined | 
|:-----|:-----|:-----| 
| static&nbsp;string  | buildQS(GSObject&nbsp;$params)  | Converts a GSObject to a query string. |
| GSObject | getParams() | Returns the 'params' field of the request. |  
| GSResponse | send(integer&nbsp;$timeout=null) | Sends the request synchronously. The method returns a GSResponse object which represents Gigya's response. Parameter: <ul><li>timeout (optional) - using this parameter you may set a timeout to this request. The timeout is the number of milliseconds till returning timeout response. If the timeout expires, the server will return a response with a "Request Timeout" error (error code 504002).</li></ul> |  
| static void | setCAFile(string&nbsp;$filename) | Give Gigya the path to the CA file on your computer. Set the filename parameter with the full path to the CA file on your computer. |  
| void | setParam(string&nbsp;$param,&nbsp;mixed&nbsp;$val) | Sets a request parameter with a value. |  
| static string | UrlEncode(string&nbsp;$value) | Applies URL encoding rules to the parameter string, and returns the outcome. |  
| void | setProxy(string $proxy,<br>string $proxyUserPass=":",<br>integer&nbsp;$proxyType=CURLPROXY_HTTP)<br> | This method provides an option to specify a proxy, through which this request will be sent. Parameters: <ul><li>**proxy** (mandatory) - IP address of the proxy.</li><li>**proxyUserPass** (optional) - This parameter allows authentication via proxy. The format of this parameter is: "username:password".</li><li>**proxyType** (optional) - This parameter sets the proxy type on the cURL session. The parameter may receive one of the two constans: CURLPROXY_HTTP (default) or CURLPROXY_SOCKS5.</li></ul> |  
| void | setCurlOptionsArray(array&nbsp;$curlArray) | This method enables setting multiple options for a cURL session, in addition to the option that is supported with the GSRequest.setProxy method. Parameter: <ul><li>apiDomain (mandatory) - The domain of the data center to be used. For example: <br><table><tr><th>Language</th><th>Code Snippet</th></tr><tr><td>PHP</td><td><pre lang="php">setAPIDomain("<Data_Center>");      </pre></td></tr></table></li></ul> |  



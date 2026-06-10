# Description  

This class is used for sending a request to SAP Customer Data Cloud from Gigya Service.  

## Constructor Summary  


| Constructor  | Description | 
|:-----|:-----| 
| GSRequest(string&nbsp;$apiKey,<br>string&nbsp;$secretKey,<br>string&nbsp;$apiMethod,<br>GSObject&nbsp;$params&nbsp;=&nbsp;null,<br>boolean&nbsp;$useHTTPS&nbsp;=&nbsp;false,<br>string $userKey&nbsp;=&nbsp;null)  |  Constructs a request using the following parameters: <ul><li>apiKey - Your Gigya API-Key which can be obtained from the DashboardInformation published on non-SAP site section on Gigya's website (Read more in the Site Selector documentation).</li><li>secretKey - Your Gigya Secret-Key which can be obtained from the DashboardInformation published on non-SAP site section on Gigya's website (Read more in the Site Selector documentation).</li><li>apiMethod - The Gigya API method to call, including namespace. For example: 'socialize.getUserInfo'. Please refer to the REST API reference for the list of available methods.</li><li>params (optional) - A GSObject that contains the parameters for the Gigya API method to call. Please refer to the REST API reference and find in the specific method reference the list of method parameters.</li><li>useHTTPS (optional) - If you wish to send the request to Gigya using HTTPS, set this parameter to TRUE. By default the request is sent using HTTP in SDK versions < 2.16.0.</li><li>userKey (optional) - A key of an admin/application user with extra permissions. If this parameter is provided, then the secretKey parameter is assumed to be the admin user's secret key and not the site's secret key. **Note**: you may pass an OAuth 2.0Information published on non-SAP site access_token instead of passing APIKey+SecretKey. Pass the access_token as the first parameter (instead of APIKey) and null as the second (instead secretKey). Learn more about OAuth 2.0 and how to receive an access_token here</li><li>accessToken - The access token that was earlier obtained in the login process.</li><li>apiMethod - The Gigya API method to call, including namespace. For example: 'socialize.getUserInfo'. Please refer to the REST API reference for the list of available methods.</li></ul> |  


## Method Summary  


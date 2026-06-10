# Description  

This class is used for sending a request to SAP Customer Data Cloud from Gigya Service.  

## Constructor Summary  


| Constructor  | Description | 
|:-----|:-----|  ",
| GSRequest(string $apiKey,\n\nstring $secretKey,\n\nstring $apiMethod,\n\nGSObject$params = null,\n\nboolean $useHTTPS = false,\n\nstring $userKey = null)  | Constructs a request using the following parameters:\n\napiKey - Your Gigya API-Key which can be obtained from the Dashboard section on Gigya's website (Read more in the Site Selector documentation).\n\nsecretKey - Your Gigya Secret-Key which can be obtained from the Dashboard section on Gigya's website (Read more in the Site Selector documentation).\n\napiMethod - The Gigya API method to call, including namespace. For example: 'socialize.getUserInfo'. Please refer to the REST API reference for the list of available methods.\n\nparams (optional) - A GSObject that contains the parameters for the Gigya API method to call. Please refer to the REST API reference and find in the specific method reference the list of method parameters.\n\nuseHTTPS (optional) - If you wish to send the request to Gigya using HTTPS, set this parameter to TRUE.\n\nBy default the request is sent using HTTP in SDK versions < 2.16.0.\n\nuserKey (optional) - A key of an admin/application user with extra permissions. If this parameter is provided, then the secretKey parameter is assumed to be the admin user's secret key and not the site's secret key.\n\nNote: you may pass an OAuth 2.0 access_token instead of passing APIKey+SecretKey. Pass the access_token as the first parameter (instead of APIKey) and null as the second (instead secretKey). Learn more about OAuth 2.0 and how to receive an access_token here.\n\naccessToken - The access token that was earlier obtained in the login process.\n\napiMethod - The Gigya API method to call, including namespace. For example: 'socialize.getUserInfo'. Please refer to the REST API reference for the list of available methods. | 


## Method Summary  


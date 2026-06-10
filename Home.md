# PHP Server SDK for SAP Customer Data Cloud  

This document is a practical step-by-step guide for programmers who wish to integrate the Gigya service into their PHP application. Follow the steps below to get started, and use the [Library Reference](https://github.com/SAP/gigya-php-sdk/wiki/1-%E2%80%90-PHP-Reference) while implementing.  


## Supported PHP Versions

The Latest PHP SDK supports:

- PHP 7.x - 8.x.
- HHVM

## Library Guide and Download

Follow these steps to integrate this library in your PHP application:

### Download and Installation

#### Standalone
1. Clone the [repo](https://github.com/SAP/gigya-php-sdk)
2. Run
   ```
   composer update
   ```

#### In a project
1. Run
   ```
   composer config repositories.gigyaphpsdk git https://github.com/SAP/gigya-php-sdk.git
   ```
2. Run
   ```
   composer require gigya/php-sdk
   ```

It will now be possible to autoload Gigya PHP SDK:

```php
use Gigya\PHP
```

If you are upgrading from a former version, make sure to read the SDK's [Change Log](https://github.com/SAP/gigya-php-sdk/wiki/Changelog-(deprecated)) or [Release Notes](https://github.com/SAP/gigya-php-sdk/releases).

### Next Steps
1. [Obtain Gigya's APIKey and Secret key](https://github.com/SAP/gigya-php-sdk/wiki#obtaining-gigyas-apikey-and-secret-key).
2. [Include GSSDK.php in your PHP application](https://github.com/SAP/gigya-php-sdk/wiki#including-gssdk-in-your-php-application).
3. [Log the user in](https://github.com/SAP/gigya-php-sdk/wiki#logging-in-the-user).
4. [Use Gigya's API - Send Requests](https://github.com/SAP/gigya-php-sdk/wiki#sending-a-request).
5. [Optional: incorporate security measures](https://github.com/SAP/gigya-php-sdk/wiki#sending-a-request).

### Obtaining Gigya's APIKey and Secret key

Making API calls requires an API Key and a Secret Key which are obtained from the Site Dashboard page of the SAP Customer Data Cloud admin console. The Secret Key must be kept secret and never transmitted to an untrusted client or over insecure networks. The API Key and the Secret Key are required parameters in each request (further ahead in this document you will find guidance for [sending requests](https://github.com/SAP/gigya-php-sdk/wiki#sending-a-request)).  

Note that using a partner secret key for signing requests is no longer officially supported. you should always use authorization bearer tokens or application key/secret pair for server side implementations.  



### Including GSSDK in your PHP Application

To get started, you'll need to add Gigya PHP SDK to your application:

1. Copy all PHP SDK files to the same location of your PHP application path (get the file from the GitHub repo).
2. Include the GSSDK.php file in your PHP application:

```php
include_once "/PATH_TO/GSSDK.php";
```

Give the relative path to the location of the GSSDK.php file.

You should now be able to compile your project successfully.

## Logging in the User

The first interaction with Gigya must always be logging in. If the user is not logged in, you cannot access their social profile nor perform social activities, such as setting their status. Sending requests requires an identified Gigya user (the identification of whom is performed using the UID parameter) with an active session. A user session is created when a user logs in via the Gigya service. Log users in through your client application using our Web SDK methods: [socialize.login](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4176b0ef70b21014bbc5a10ce4041860.html), [socialize.notifyLogin](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41773d6170b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP), or using our ready made [Login Widget](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/417916f470b21014bbc5a10ce4041860.html).  

<img src="https://help.sap.com/doc/8b8d6fffe113457094a17701f63e3d6a/SHIP/en-US/loioa944d20b6cae10149d7e4133e4041860_LowRes.gif" />

To learn more about the login process, see [Social Login](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4172d0a670b21014bbc5a10ce4041860.html).

## Sending a Request

After you have logged in the user, you may use the [GSRequest](https://github.com/SAP/gigya-php-sdk/wiki/1.3-Class-GSRequest-PHP) class to access the user profile and perform various activities. This is implemented using GSRequest's send method. The following code sends a request to set the current user's status to "I feel great":

```php
// Define the API-Key and Secret key (the keys can be obtained from your site setup page on Gigya's website).
$apiKey = "PUT-YOUR-APIKEY-HERE";
$secretKey = "PUT-YOUR-SECRET-KEY-HERE";
// Step 1 - Defining the request
$method = "socialize.setStatus";
$request = new GSRequest($apiKey,$secretKey,$method);
// Step 2 - Adding parameters
$request->setParam("UID", "PUT-UID-HERE"); // set the "UID" parameter to user's ID
$request->setParam("status", "I feel great"); // set the "status" parameter to "I feel great"
// Step 3 - Sending the request
$response = $request->send();
// Step 4 - handling the request's response.
if($response->getErrorCode()==0)
{ // SUCCESS! response status = OK
  echo "Success in setStatus operation.";
}
else
{ // Error
  echo ("Got error on setStatus: " . $response->getErrorMessage());
  error_log($response->getLog());
}
```

### Step 1: Defining the request

Create a [GSRequest](https://github.com/SAP/gigya-php-sdk/wiki/1.3-Class-GSRequest-PHP) instance:

```php
$method = "socialize.setStatus";

$request = new GSRequest($apiKey,$secretKey,$method);
```

The parameters of the [GSRequest](https://github.com/SAP/gigya-php-sdk/wiki/1.3-Class-GSRequest-PHP) constructor are:

- apiKey
- secretKey

**Note**  
For instructions for obtaining these keys, see above.

- method - the Gigya API method to call, including namespace. For example: 'socialize.getUserInfo'. Refer to the [REST API reference](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/416d906d70b21014bbc5a10ce4041860.html) for the list of available methods.

### Step 2: Adding parameters

After creating the GSRequest object, use the setParam method to add parameters to the request:

```php
$request->setParam("param1", "value1");
$request->setParam("param2", "value2");
...
```

When a parameter is a complex object, use the [GSObject](https://github.com/SAP/gigya-php-sdk/wiki/1.2-Class-GSObject-PHP) class. See example in the Appendix below.

**Note**  
In the [REST API reference](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/416d906d70b21014bbc5a10ce4041860.html) you may find the list of available Gigya API methods and the list of parameters per each method.

### Step 3: Sending the request

Execute GSRequest's send method:

```php
$response = $request->send();
```

The method returns a [GSResponse](https://github.com/SAP/gigya-php-sdk/wiki/1.4-Class-GSResponse-PHP) object, which is handled in the next step.

**Note**  
By default, requests to the Gigya API are sent using the "us1.gigya.com" domain. If your site has been set up to use another of our data centers, you have to specify that the request should be sent to the specific data center. You must add the following line of code before calling the Send method:

```php
$request->setAPIDomain("<Data_Center>");
```

If you are not sure of your site's data center, see [Finding Your Data Center](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41573b6370b21014bbc5a10ce4041860.html).

See the [GSRequest](https://github.com/SAP/gigya-php-sdk/wiki/1.3-Class-GSRequest-PHP) documentation for more information.

### Step 3: Handling the Response

Use the [GSResponse](https://github.com/SAP/gigya-php-sdk/wiki/1.4-Class-GSResponse-PHP) object to check the status of the response, and to receive response data:

```php
if($response->getErrorCode()==0)
{ // SUCCESS! response status = OK
  echo "Success in setStatus operation.";
}
else
{ // Error
  echo ("Got error on setStatus: " . $response->getErrorMessage());
  error_log($response->getLog());
}
```

The [GSResponse](https://github.com/SAP/gigya-php-sdk/wiki/1.4-Class-GSResponse-PHP) object includes data fields. For each request method, the response data fields are different. Refer to REST API reference for the list of response data fields per method.

For example - handling a [socialize.getUserInfo](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/417637a470b21014bbc5a10ce4041860.html) response:

The response of 'socialize.getUserInfo' includes a 'user' object.

```php
// Sending 'socialize.getUserInfo' request
$request = new GSRequest($apiKey,$secretKey,"socialize.getUserInfo");
$request->setParam("UID", "PUT-UID-HERE"); // set the "UID" parameter to user's ID
$response = $request->send();
// Handle 'getUserInfo' response
if ($response->getErrorCode()==0) 
{ // SUCCESS! response status = OK
  $nickname = $response->getString("nickname","");
  $age= $response->getInt("age",0);
  echo ("User name: " . $nickname . "; The user's age: " . $age);
}
else
{
  echo ("Got error on getUserInfo: " . $response->getErrorMessage());
  error_log($response->getLog());
}
```

## Optional - Incorporating Security Measures

### Validating Signatures

Signature validation is only necessary and supported when validating the signature of a response that was received on the client side and then passed to the server. Server-to-server calls do not contain the UIDSignature or signatureTimestamp properties in the response.

The Gigya service supports a mechanism to verify the authenticity of the Gigya processes, to prevent fraud. When Gigya sends you information about a user, your server needs to know that it is actually coming from Gigya. For that cause, Gigya attaches a cryptographic signature to the responses that include user information. We highly recommend validating the signature. The [SigUtils](https://github.com/SAP/gigya-php-sdk/wiki/1.5-Class-SigUtils-PHP) class is a utility class for generating and validating signatures.

For example, Gigya signs the socialize.getUserInfo method response. The following code validates the signature received with the 'socialize.getUserInfo' method response:

```php
// Handle 'socialize.getUserInfo' response
if ($response->getErrorCode()==0)
{ // SUCCESS! response status = OK
// Validate the signature
  $valid = SigUtils::validateUserSignature($response->getString("UID",""), $response->getString("signatureTimestamp",""),
  $secretKey, $response->getString("UIDSignature",""));
  if ($valid)
  {
    echo ("signature is valid");
  }
  else
  {
    echo ("Fraud!!!");
  }
}
```

The parameters of the **validateUserSignature** method are:

- UID - the user's unique ID
- signatureTimestamp - The GMT time of the response in UNIX time format (i.e. the number of seconds since Jan. 1st 1970). The method validates that the timestamp is within five minutes of the current time on your server.
- secretKey - The key to verification is your partner's "Secret Key". Your secret key (provided in BASE64 encoding) is located at the bottom of the Dashboard section of the SAP Customer Data Cloud admin console.
- UIDSignature - the cryptographic signature.

All the parameters, with the exception of the secretKey, should be taken from the 'User' object received with the 'getUserInfo' method response.

The method returns a Boolean value, signifying if the signature is valid or not.

## Appendix II - Demo Site

The [Daily Recipe](https://gigyademo.com) is a Gigya demo site written in PHP and JavaScript. This demo site outlines how to make a web site social using Gigya's platform. The demo uses the [PHP SDK](https://github.com/SAP/gigya-php-sdk/wiki) for SAP Customer Data Cloud and the [Web SDK](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/417f1e0c70b21014bbc5a10ce4041860.html). The demo site's code is available for you to [download](https://gigyademo.com/bin/resources/demosite/raas-demo-2.3.936b.zip), use, and learn about the site's implementation.

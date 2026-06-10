# Description  

Used for passing parameters, for example when issuing requests or receiving response data. The object holds [key, value] pairs. The key represents a parameter name (type String) and the value may be one of the following types:

- string

- Boolean

- int

- long

- double

- [GSObject](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4146550f70b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP)

- [GSArray](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41462e8870b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP)  


## Constructor Summary  

| Constructor  | Description | 
|:-----|:-----| 
| GSObject()  | Construct a GSObject from a JSON string. Throws an Exception if unable to parse the JSON string. | 
| GSObject(string $json)  | undefined | 

## Method Summary  

| Return  | Method | 
|:-----|:-----| 
| void  | clear() | 
| integer  | getInt(string $key [, integer $defaultValue]) | 
| double  | getDouble(string $key [, double $defaultValue]) | 
| long  | getLong(string $key [, long $defaultValue]) | 
| bool  | getBool(string $key [, bool $defaultValue]) | 
| string  | getString(string $key [, string $defaultValue]) | 
| GSObject  | getObject(string $key) | 
| GSArray  | getArray(string $key) | 
| array  | getKeys() | 
| void  | parseQueryString(string $qs) | 
| void  | parseURL(string $url) | 
| Boolean  | containsKey(string $key) | 
| void  | put(string $key, mixed $value) | 
| void  | remove(string $key) | 
| string  | toJsonString() | 
| string  | toString() | 


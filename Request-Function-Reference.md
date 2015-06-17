function execute(): Executes the request.
------------
@return Boolean(true|false).
```php
$request->execute();

```

function request(): Returns information about the request.
------------
@return Object instanceof stdClass.
```php
$request_info = $request->request();
echo "Request Info:\n";
echo "URL: {$request_info->url}\n";
echo "Method: {$request_info->method}\n";
foreach($request_info->params as $key => $value) echo "Parameter: {$key}: {$value}\n";
foreach($request_info->headers as $key => $value) echo "Header: {$key}: {$value}\n";
echo "Client Authentication: " . ($request_info->auth == true ? "Yes" : "No") . "\n";

```

function parameter(): Returns / Sets a parameter.
------------
@param String $name: The name of the parameter you want to get / set.  
@param String $value (Optional): The new value of the parameter.  
@return void.
```php
$request->parameter($parameter_name); // Get
$request->parameter($parameter_name, $value); // Set

```

function response(): Returns the response.
------------
@param Integer $response_type (Optional): How the response should be parsed(?) and returned.  
@return (String|Array|Object|null).

Valid values for $response_type are:
- OAuth2::responseText: will return the plain text response
- OAuth2::responseJSONArray: will parse the response as json and return it as an array
- OAuth2::responseJSONObject: will parse the response as json and return it as an object
- OAuth2::responseQueryStringArray: will parse the response as a query string and return it as an array
- OAuth2::responseQueryStringObject: will parse the response as a query string and return it as an object
- OAuth2::responseXMLArray: will parse the response as xml and return it as an array
- OAuth2::responseXMLObject: will parse the response as xml and return it as an object
- OAuth2::responseSimpleXMLObject: will parse the response as xml and return it as a SimpleXML object

```php
$response_text = $request->response();
$response_objectfromjson = $request->response(OAuth2::responseJSONObject);
$response_arrayfromquerystring = $request->response(OAuth2::responseQueryStringArray);
$response_simplexmlobject = $request->response(OAuth2::responseSimpleXMLObject);

```

function responseHeaders(): Returns the response headers as an array.
------------
@return (Array|null).
```php
$headers = $request->responseHeaders();

```

function responseObject(): Returns the response json-decoded as an object.
------------
@return (Object instanceof stdClass|null).
```php
$response = $request->responseObject();

```

function responseArray(): Returns the response json-decoded as an array.
------------
@return (Array|null).
```php
$response = $request->responseArray();

```

function responseQueryString(): Returns the response parsed as a query string as an object.
------------
@return (Object instanceof stdClass|null).
```php
$response = $request->responseQueryString();

```

function responseXMLObject(): Returns the response parsed as xml as an object.
------------
@return (Object instanceof stdClass|null).
```php
$response = $request->responseXMLObject();

```

function errorInfo(): Returns the error from the last request.
------------
@return (String|null).
```php
$error = $request->errorInfo();
if($error != null) echo "OAuth Provider returned an error: " . print_r($error, true) . "\n";

```

function close(): Closes the cURL resource and sets it to null.
------------
This is automatically executed when the object is destroyed.

@return void.
```php
$request->close();

```
__-- OR --__
```php
$request = null;
unset($request);

```
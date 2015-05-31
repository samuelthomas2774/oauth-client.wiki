function execute(): Executes the request.
------------
@return void.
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
@param String $value (Optional): The value of the parameter.  
@return void.
```php
$request->parameter($parameter_name); // Get
$request->parameter($parameter_name, $value); // Set

```

function response(): Returns the response as a plain text string.
------------
@param Int $response_type (Optional): How the response should be parsed and returned
@return (String|null).
```php
$response_text = $request->response();
$response_objectfromjson = $request->response(OAuth2::responseJSONObject);
$response_arrayfromquerystring = $request->response(OAuth2::responseQueryStringArray);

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

function errorInfo(): Returns the error from the last request.
------------
@return (String|null).
```php
$error = $request->errorInfo();
if($error != null) echo "Facebook returned an error: " . print_r($error, true) . "\n";

```

function close(): Closes the cURL resource and sets it to null.
------------
This is automatically executed when the object is destroyed.

@return void.
```php
$request->close();
unset($request);

```
__-- OR --__
```php
$request = null;
unset($request);

```
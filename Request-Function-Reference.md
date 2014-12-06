function execute(): Executes the request.
------------
@return void.
<pre>$request->execute();</pre>

function request(): Returns information about the request.
------------
@return Array.
<pre>$request_info = $request->request();
echo "Request Info:\n";
echo "URL: {$request_info["url"]}\n";
echo "Method: {$request_info["method"]}\n";
echo "Parameters: {$request_info["params"]}\n";
echo "Headers: {$request_info["headers"]}\n";
echo "Client Authentication: {$request_info["auth"]}\n";</pre>

function parameter(): Returns / Sets a parameter.
------------
@param String $name: The name of the parameter you want to get / set.  
@param String $value (Optional): The value of the parameter.  
@return void.
<pre>$request->parameter($parameter_name); // Get
$request->parameter($parameter_name, $value); // Set</pre>

function response(): Returns the response as a plain text string.
------------
@return (String|null).
<pre>$response = $request->response();</pre>

function responseHeaders(): Returns the response headers as an array.
------------
@return (Array|null).
<pre>$headers = $request->responseHeaders();</pre>

function responseObject(): Returns the response json-decoded as an object.
------------
@return (Object instanceof stdClass|null).
<pre>$response = $request->responseObject();</pre>

function responseArray(): Returns the response json-decoded as an array.
------------
@return (Array|null).
<pre>$response = $request->responseArray();</pre>

function errorInfo(): Returns the error from the last request.
------------
@return (String|null).
<pre>$error = $request->errorInfo();
if($error != null) echo "Facebook returned an error: " . print_r($error, true) . "\n";</pre>

function close(): Closes the cURL resource and sets it to null.
------------
This is automatically executed when the object is destroyed.

@return void.
<pre>$request->close();
unset($request);</pre>
__-- OR --__

<pre>$request = null;
unset($request);</pre>

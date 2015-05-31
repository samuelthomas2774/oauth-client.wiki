function \__construct(): Creates a new OAuth2 object.
------------
@param (Integer|String) $client_id: The client_id given to you by the provider.  
@param String $client_secret: The client_secret given to you by the provider.  
@param Array $options (Optional): An array of options to set. See Options Reference for more details on what you can put here.  
@return void.
```php
$oauth = new OAuth2($client_id, $client_secret, Array(
	// See Options Reference for more details on what you can put here.
));

```

function api(): Makes a new request to the server's API.
------------
@param String $method: The request method. Must be GET, POST, PUT, or DELETE.  
@param String $url: The URL to send the request to.  
@param Array $params (Optional): An array of parameters to include in the request. This must be an array for GET, POST and DELETE requests, and a string for PUT requests. For GET and DELETE requests this must be an array that will be encoded and added to the query string. For POST requests this must be an array that will be encoded and set as the request body. FOR PUT requests this must be a string that will be set as the request body.  
@param Array $headers (Optional): An array of HTTP headers to be included in the request.  
@param Boolean $auth (Optional): If true, the client credientails (app_id and app_secret) will be included in the Authorization header.  
@return Object instanceof OAuthRequest.
```php
$request = $oauth->api("GET", "/me", Array("fields" => "id,name"));
// See Request Function Reference for more information on what you can do with the returned object.

```

function getAccessTokenFromCode(): Exchanges the code for an access token.
------------
@param String $redirect_url: The URL given to OAuth::loginURL(). Must match exactly or the provider's API will throw an error.  
@param String $code (Optional): The code to exchange for a token.  
@param (Boolean|String) $state (Optional): If false, the $_GET["state"] parameter will not be checked. This should only be changed if you keep getting the error "Invalid state parameter.".  
@return void.
```php
$oauth->getAccessTokenFromCode("http://example.com/facebook/code.php");
echo "The server returned the access token {$oauth->accessToken()}\nfrom the code {$_GET['code']}\n";

```

function validateAccessToken(): Returns true if the access token is valid, otherwise returns false.
------------
@param String $access_token (Optional): The access token to check. Default is the current access token.  
@return Boolean.
```php
if($oauth->validateAccessToken()) {
	echo "The current access token is valid!\n";
} else {
	echo "The current access token is not valid.\n";
}

```

function loginURL(): Returns the URL for the Login Dialog.
------------
@param String $redirect_url: The URL you want to redirect to with a code.  
@param Array $permissions (Optional): An array of permissions (scopes) you want to request.  
@param Array $params (Optional): An array of parameters you want to include in the url.
@return String.
```php
$login_url = $oauth->loginURL("http://example.com/facebook/code.php");
echo "Click the link to authorize me to access Facebook: &lt;a href=\"{$login_url}\"&gt;{$login_url}&lt;/a&gt;\n";

```

function loginButton(): Returns the URL for the Login Dialog wrapped in a HTML &lt;a&gt; tag.
------------
@param Array $button_text: Text you want displayed in the button. HTML will be filtered.  
@param String $redirect_url: The URL you want to redirect to with a code.  
@param Array $permissions (Optional): An array of permissions (scopes) you want to request.  
@param Array $params (Optional): An array of parameters you want to include in the url.  
@return String.
```php
$login_button = $oauth->loginButton("Login with Facebook", "http://example.com/facebook/code.php");
echo "Click the link to authorize me to access Facebook:&lt;br /&gt;\n{$login_button}\n";

```

function loginRedirect(): Redirects the url to the Login Dialog and stops the script.
------------
@param String $redirect_url: The URL you want to redirect to with a code.  
@param Array $permissions (Optional): An array of permissions (scopes) you want to request.  
@param Array $params (Optional): An array of parameters you want to include in the url.  
@return void.
```php
$oauth->loginRedirect("http://example.com/facebook/code.php");

```

function accessToken(): Returns / Sets the current access token.
------------
@param Array $token (Optional): The access token you want to set.  
@return void.
```php
$oauth->accessToken(); // Get
$oauth->accessToken($new_access_token); // Set

```

function options(): Returns / Sets an option.
------------
@param String $name: The name of the option.  
@param * $value (Optional): Value to set the option to.  
@return (*|void).
```php
$oauth->options($option_name); // Get
$oauth->options($option_name)[$option_name_2]; // Get from array
$oauth->options($option_name, $value); // Set
$oauth->options($option_name, Array($option_name_2 => $value)); // Set from array. Other propertys of the array will remain set

```

function client(): Returns an array including the app's id and secret.
------------
@return Object instanceof stdClass.
```php
$app_id = $oauth->client()->id;
$app_secret = $oauth->client()->secret;

```

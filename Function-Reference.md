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

function autorun(): Completes tasks automatically.
------------
@param Array $allowedactions (Optional): An array of actions this function is allowed to execute.  
@return Integer: The action that was executed.
```php
$action = $oauth->autorun();
echo "Executed action {$action}\n";

```

function api(): Makes a new request to the server's API.
------------
@param String $method: The request method. Must be OAuth2::GET, OAuth2::POST, OAuth2::PUT, or OAuth2::DELETE.  
@param String $url: The URL to send the request to.  
@param Array $params (Optional): An array of parameters to include in the request. This must be an array for GET, POST and DELETE requests, and a string for PUT requests. For GET and DELETE requests this must be an array that will be encoded and added to the query string. For POST requests this must be an array that will be encoded and set as the request body. For PUT requests this must be a string that will be set as the request body.  
@param Array $headers (Optional): An array of HTTP headers to be included in the request.  
@param Boolean $auth (Optional): If true, the client credientails (client_id and client_secret) will be included in the Authorization header.  
@return Object instanceof OAuthRequest.
```php
$request = $oauth->api(OAuth2::GET, "/me", Array("fields" => "id,name"));
// See Request Function Reference for more information on what you can do with the returned object.

```

function getAccessTokenFromCode(): Exchanges the code for an access token.
------------
@param String $redirect_url: The URL given to OAuth2::loginURL(). Must match exactly or the provider's API will throw an error.  
@param String $code (Optional): The code to exchange for a token.  
@param (Boolean|String) $state (Optional): If false, the $_GET["state"] parameter will not be checked. This should only be changed if you keep getting the error "Invalid state parameter.".  
@return Object instanceof stdClass $response: The response from the server. This may contain a refresh token.
```php
$oauth->getAccessTokenFromCode("http://example.com/facebook/code.php");
echo "The server returned the access token {$oauth->accessToken()}\nfrom the code {$_GET['code']}\n";

```

function getAccessTokenFromRefreshToken(): Exchanges a refresh token for an access token.
------------
@param String $refresh_token: The refresh token to exchange for an access token.  
@return Object instanceof stdClass $response: The response from the server. This may contain a new refresh token.
```php
$oauth->getAccessTokenFromRefreshToken($database_result->refresh_token);
echo "The server returned the access token {$oauth->accessToken()}\nfrom the refresh token {$database_result->refresh_token}\n";

```

function getAccessTokenFromUserCredentials(): Tries to get an access token with the user's username and password.
------------
@param String $username: The user's username.  
@param String $password: The user's password.  
@return Object instanceof stdClass $response: The response from the server. This may contain a new refresh token.
```php
$oauth->getAccessTokenFromUserCredentials($_POST["username"], $_POST["password"]);
echo "The server returned the access token {$oauth->accessToken()}\nfrom the username " . htmlentities($_POST["username"]) . " and password ********\n";

```

function getAccessTokenFromClientCredentials(): Tries to get an access token with the client's id and secret.
------------
@return Object instanceof stdClass $response: The response from the server.
```php
$oauth->getAccessTokenFromClientCredentials();
echo "The server returned the access token {$oauth->accessToken()}\nfrom the client id " . htmlentities($oauth->client()->id) . " and secret ********\n";

```

function validateAccessToken(): Returns true if the access token is valid, otherwise returns false.
------------
__Note:__ This function is currently only supported by OAuthFacebook and OAuthTeamViewer.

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
$login_url = $oauth->loginURL("https://example.com/facebook/code.php");
echo "Click the link to authorize me to access Facebook: &lt;a href=\"{$login_url}\"&gt;{$login_url}&lt;/a&gt;\n";

```

function loginButton(): Returns the URL for the Login Dialog wrapped in a HTML &lt;a /&gt; tag.
------------
@param Array $button_text: Text you want displayed in the button. HTML will be encoded.  
@param String $redirect_url: The URL you want to redirect to with a code.  
@param Array $permissions (Optional): An array of permissions (scopes) you want to request.  
@param Array $params (Optional): An array of parameters you want to include in the url.  
@param String $colour (Optional): A colour string. This will be the background colour of the button.  
@return String.
```php
$login_button = $oauth->loginButton("Login with Facebook", "https://example.com/facebook/code.php");
echo "Click the link to authorize me to access Facebook:&lt;br /&gt;\n{$login_button}\n";

```

function loginRedirect(): Redirects to the Login Dialog and stops the script.
------------
@param String $redirect_url: The URL you want to redirect to with a code.  
@param Array $permissions (Optional): An array of permissions (scopes) you want to request.  
@param Array $params (Optional): An array of parameters you want to include in the url.  
@return void.  
@param String $message (Optional): A message to output before stopping the script.
```php
$oauth->loginRedirect("https://example.com/facebook/code.php");

```

function iloginURL(): Returns the URL for the Implicit Login Dialog.
------------
Use this instead of OAuth2::loginURL() when you want the user's browser to handle getting the access token.

@param String $redirect_url: The URL you want to redirect to with an access token.  
@param Array $permissions (Optional): An array of permissions (scopes) you want to request.  
@param Array $params (Optional): An array of parameters you want to include in the url.  
@return String.
```php
$login_url = $oauth->iloginURL("https://example.com/facebook/code.php");
echo "Click the link to authorize me to access Facebook: &lt;a href=\"{$login_url}\"&gt;{$login_url}&lt;/a&gt;\n";

```

function iloginButton(): Returns the URL for the Implicit Login Dialog wrapped in a HTML &lt;a /&gt; tag.
------------
Use this instead of OAuth2::loginButton() when you want the user's browser to handle getting the access token.

@param Array $button_text: Text you want displayed in the button. HTML will be encoded.  
@param String $redirect_url: The URL you want to redirect to with an access token.  
@param Array $permissions (Optional): An array of permissions (scopes) you want to request.  
@param Array $params (Optional): An array of parameters you want to include in the url.  
@param String $colour (Optional): A colour string. This will be the background colour of the button.  
@return String.
```php
$login_button = $oauth->iloginButton("Login with Facebook", "https://example.com/facebook/code.php");
echo "Click the link to authorize me to access Facebook:&lt;br /&gt;\n{$login_button}\n";

```

function iloginRedirect(): Redirects to the Implicit Login Dialog and stops the script.
------------
Use this instead of OAuth2::loginRedirect() when you want the user's browser to handle getting the access token.

@param String $redirect_url: The URL you want to redirect to with an access token.  
@param Array $permissions (Optional): An array of permissions (scopes) you want to request.  
@param Array $params (Optional): An array of parameters you want to include in the url.  
@return void.  
@param String $message (Optional): A message to output before stopping the script.
```php
$oauth->iloginRedirect("https://example.com/facebook/code.php");

```

function accessToken(): Returns / Sets the current access token.
------------
@param String $token (Optional): The access token you want to set.  
@param Boolean $session (Optional): Set to false to prevent updating the session token.
@return void.
```php
$oauth->accessToken(); // Get
$oauth->accessToken($new_access_token); // Set
$oauth->accessToken($new_access_token, false); // Set without updating the access token in the session.

```

function options(): Returns / Sets an option.
------------
@param (String|Array) $name: The name of the option.  
@param * $value (Optional): Value to set the option to.  
@return (*|void).
```php
// Get (session_prefix)
$oauth->options("session_prefix");

// Get (dialog->base_url)
$oauth->options(Array("dialog", "base_url"));
$oauth->options([ "dialog", "base_url" ]);

// Set (session_prefix = "oauth_")
$oauth->options("session_prefix", "oauth_");

// Set (dialog->base_url = "https://www.facebook.com/dialog/oauth")
$oauth->options(Array("dialog", "base_url"), "https://www.facebook.com/dialog/oauth");
$oauth->options([ "dialog", "base_url" ], "https://www.facebook.com/dialog/oauth");

// Set (api->headers["X-Header"] = "X-Value"): Array will be merged
$oauth->options(Array("api", "headers"), Array("X-Header" => "X-Value"));
// or
$oauth->options([ "api", "headers", "X-Header" ], "X-Value");

```

function client(): Returns an object containing the client_id and client_secret.
------------
@return Object instanceof stdClass.
```php
$client_id = $oauth->client()->id;
$client_secret = $oauth->client()->secret;

```

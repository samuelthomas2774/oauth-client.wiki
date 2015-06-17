Options are stored in OAuth2::options and can be changed when creating the object with the $options array/object, or by calling OAuth2::options($name, $value) after the object has been created.

session_prefix: Prefix for session data.
------------
To disable session data set this to false.  
Set this to any string to enable session data and prepend this string to all variable names.

<pre>@values Boolean(false).
@values String(*) *.
@default String "oauth_".
@default/OAuthFacebook String "facebook_".
@default/OAuthGoogle String "google_".
@default/OAuthMicrosoft String "microsoft_".
@default/OAuthYahoo String "yahoo_".
@default/OAuthGitHub String "github_".
@default/OAuthLinkedIn String "linkedin_".
@default/OAuthSpotify String "spotify_".</pre>

dialog->base_url: URL of the Login Dialog.
------------
This must be a valid URL and __must not__ contain "?".

<pre>@values String(*) *.
@default String "https://mydatastore.com/oauth/authorize". // **MUST** be changed
@default/OAuthFacebook String "https://facebook.com/v2.3/dialog/oauth".
@default/OAuthGoogle String "https://accounts.google.com/o/oauth2/auth".
@default/OAuthMicrosoft String "https://login.live.com/oauth20_authorize.srf".
@default/OAuthYahoo String "https://api.login.yahoo.com/oauth2/request_auth".
@default/OAuthGitHub String "https://github.com/login/oauth/authorize".
@default/OAuthLinkedIn String "https://www.linkedin.com/uas/oauth2/authorize".
@default/OAuthSpotify String "https://accounts.spotify.com/authorize".</pre>

dialog->scope_separator: Separator for the scope parameter.
------------
Separator of scopes in the scope parameter for the Login Dialog.

<pre>@values String(1) *.
@default String ",".
@default/OAuthFacebook String ",".
@default/OAuthGoogle String " ".
@default/OAuthMicrosoft String " ".
@default/OAuthYahoo String " ".
@default/OAuthGitHub String ",".
@default/OAuthLinkedIn String " ".
@default/OAuthSpotify String " ".</pre>

api->base_url: Base URL for the OAuth2::api() function.
------------
Unless the $url parameter passed to OAuth2::api() is a valid URL, this will be prepended to the URL for all requests.

<pre>@values String(*) *.
@default String "https://api.mydatastore.com". // **MUST** be changed
@default/OAuthFacebook String "https://graph.facebook.com/v2.3".
@default/OAuthGoogle String "https://www.googleapis.com/oauth2/v2".
@default/OAuthMicrosoft String "https://apis.live.net/v5.0".
@default/OAuthYahoo String "https://social.yahooapis.com/v1".
@default/OAuthGitHub String "https://api.github.com".
@default/OAuthLinkedIn String "https://api.linkedin.com/v1".
@default/OAuthSpotify String "https://api.spotify.com/v1".</pre>

api->token_auth: Automatically attach the access token to requests made by OAuth2::api().
------------
To disable automatically sending an access token set this to false.  
To send the access token in the access_token parameter set this to true or 1.  
To send the access token in the Authorization header set this to 2.

<pre>@values Boolean(true|false).
@values Integer(1|2).
@default Boolean(true).
@default/OAuthFacebook Boolean(true).
@default/OAuthGoogle Boolean(true).
@default/OAuthMicrosoft Boolean(true).
@default/OAuthYahoo Boolean(true).
@default/OAuthGitHub Boolean(false).
@default/OAuthLinkedIn Integer(2).
@default/OAuthSpotify Integer(2).</pre>

api->headers: An array of default headers for requests made by OAuth2::api().
------------
This should be an associative array of HTTP headers to send with the request.  
Headers set here can be overwritten by adding it to the $headers parameter when creating the request.  
Example: Array("X-Custom-Header" => "Header Value") will add "X-Custom-Header: Header Value" to the request headers.

<pre>@values Array().
@default Array("User-Agent" => "OAuth 2.0 Client https://github.com/samuelthomas2774/oauth-client").
@default/OAuthFacebook Array("User-Agent" => "OAuth 2.0 Client https://github.com/samuelthomas2774/oauth-client").
@default/OAuthGoogle Array("User-Agent" => "OAuth 2.0 Client https://github.com/samuelthomas2774/oauth-client").
@default/OAuthMicrosoft Array("User-Agent" => "OAuth 2.0 Client https://github.com/samuelthomas2774/oauth-client").
@default/OAuthYahoo Array("User-Agent" => "OAuth 2.0 Client https://github.com/samuelthomas2774/oauth-client").
@default/OAuthGitHub Array("User-Agent" => "OAuth 2.0 Client https://github.com/samuelthomas2774/oauth-client").
@default/OAuthLinkedIn Array("User-Agent" => "OAuth 2.0 Client https://github.com/samuelthomas2774/oauth-client", "X-Li-Format" => "json").
@default/OAuthSpotify Array("User-Agent" => "OAuth 2.0 Client https://github.com/samuelthomas2774/oauth-client").</pre>

api->callback: Function to be exected after the request has been executed.
------------
A function to be executed after a request has been executed.  
The function should accept three parameters:
- Object instanceof OAuth2.
- Object instanceof OAuthRequest.
- cURL.

<pre>@values Function(OAuth2 $oauth, OAuthRequest $request, $curl).
@default null.
@default/OAuthFacebook null.
@default/OAuthGoogle null.
@default/OAuthMicrosoft null.
@default/OAuthYahoo null.
@default/OAuthGitHub null.
@default/OAuthLinkedIn null
@default/OAuthSpotify null.</pre>

requests->{"/oauth/token"}: OAuth 2.0 Token endpoint.
------------
The URL of the token endpoint.  
This is used by:
- OAuth2::getAccessTokenFromCode();

<pre>@values String(*) *.
@default String "/oauth/token".
@default/OAuthFacebook String "/oauth/access_token".
@default/OAuthGoogle String "https://accounts.google.com/o/oauth2/token".
@default/OAuthMicrosoft String "https://login.live.com/oauth20_token.srf".
@default/OAuthYahoo String "https://api.login.yahoo.com/oauth2/get_token".
@default/OAuthGitHub String "https://github.com/login/oauth/access_token".
@default/OAuthLinkedIn String "https://www.linkedin.com/uas/oauth2/accessToken".
@default/OAuthSpotify String "https://accounts.spotify.com/api/token".</pre>

requests->{"/oauth/token:response"}: Sets the response type for the OAuth 2.0 Token endpoint.
------------
The Response Type of the token endpoint.  
This is used by:
- OAuth2::getAccessTokenFromCode();
- OAuth2::validateAccessToken();

<pre>@values String(*) "json"|"query"|"xml".
@default String "json".
@default/OAuthFacebook String "query".
@default/OAuthGoogle String "json".
@default/OAuthMicrosoft String "json".
@default/OAuthYahoo String "json".
@default/OAuthGitHub String "query".
@default/OAuthLinkedIn String "json".
@default/OAuthSpotify String "json".</pre>

requests->{"/oauth/token/debug"}: URL for debugging access tokens.
------------
The URL of the token endpoint.  
This is used by:
- OAuth2::validateAccessToken();

<pre>@values String(*) *.
@default String "/oauth/token/debug".
@default/OAuthFacebook String "/debug_token".
@default/OAuthGoogle String "https://accounts.google.com/o/oauth2/token". // The OAuth::validateAccessToken() function is not available for Google yet.
@default/OAuthMicrosoft String "https://login.live.com/oauth20_token.srf". // The OAuth::validateAccessToken() function is not available for Microsoft yet.
@default/OAuthYahoo String "https://api.login.yahoo.com/oauth2/get_token". // The OAuth::validateAccessToken() function is not available for Yahoo yet.
@default/OAuthGitHub String "https://github.com/login/oauth/access_token". // The OAuth::validateAccessToken() function is not available for GitHub yet.
@default/OAuthLinkedIn String "https://www.linkedin.com/uas/oauth2/accessToken". // The OAuth::validateAccessToken() function is not available for LinkedIn yet.
@default/OAuthSpotify String "https://accounts.spotify.com/api/token". // The OAuth::validateAccessToken() function is not available for Spotify yet.</pre>

errors->throw: throw new Exception() on error.
------------
To enable throwing Exceptions on errors set this to true.  
To disable throwing Exceptions on errors set this to false.  
`$request->execute()` will always return true if the request was successful, and false if not.  
If `$request->execute()` returns false, you will have to check `$oauth->error` or `$request->error` to see details about the error returned from the server.  
Exceptions are still thrown for invalid function parameters even if this is set to false.

<pre>@values Boolean(true|false).
@default Boolean(false).
@default/OAuthFacebook Boolean(false).
@default/OAuthGoogle Boolean(false).
@default/OAuthMicrosoft Boolean(false).
@default/OAuthYahoo Boolean(false).
@default/OAuthGitHub Boolean(false).
@default/OAuthLinkedIn Boolean(false).
@default/OAuthSpotify Boolean(false).</pre>

access_token: Set a default access token when creating the object.
------------
__Note:__ This can only be used when creating the object.  
When this is set, the constructor will not search the session data for an access token.  
When an access token is set like this, the access token in the session will not be updated.  
This is useful when the built-in session functionality is disabled.

<pre>@values String(*) *.
@default null.
@default/OAuthFacebook null.
@default/OAuthGoogle null.
@default/OAuthMicrosoft null.
@default/OAuthYahoo null.
@default/OAuthGitHub null.
@default/OAuthLinkedIn null.
@default/OAuthSpotify null.</pre>

OAuthFacebook/api->version: Preset API and Login Dialog setting.
------------
__Note:__ This can only be used when creating the object.  
__Note:__ This is only supported by OAuthFacebook. Other classes will ignore this.  
This can also be set with the OAuthFacebook::setVersion() method.
When this is set, the constructor will replace dialog->base_url, dialog->scope_separator, api->base_url, requests->{"/oauth/token"}, requests->{"/oauth/token:response"} and requests->{"/oauth/token/debug"} with default values.

This supports setting the Graph API version to:
- v1.0 (1)
- v2.0 (2)
- v2.1 (2.1)
- v2.2 (2.2)
- v2.3 (2.3)

<pre>@values Integer(1|2).
@values Float(2.1|2.2|2.3).
@default/OAuthFacebook null.</pre>
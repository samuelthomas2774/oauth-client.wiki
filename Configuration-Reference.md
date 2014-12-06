__Note:__ All options are stored in an array. Options like dialog->base_url is not in an object, but an array, so it's real name is OAuth::options["dialog"]["base_url"], not OAuth::options["dialog"]->base_url. See [Function Reference](/samuelthomas2774/oauth-client/wiki/Function-Reference) for more information about updating options and how they are stored.

session_prefix: Prefix for session data.
------------
To disable session data set this to false.  
Set this to any string to enable session data and use this string as a prefix to all variable names.

<pre>@values Boolean(false).
@values String(*) *.
@default String "oauth_".
@default/OAuthFacebook String "facebook_".
@default/OAuthGoogle String "google_".
@default/OAuthMicrosoft String "microsoft_".
@default/OAuthYahoo String "yahoo_".</pre>

dialog->base_url: URL of the Login Dialog.
------------
This must be a valid URL and __must not__ contain "?".

<pre>@values String(*) *.
@default String "https://facebook.com/dialog/oauth".
@default/OAuthFacebook String "https://facebook.com/v2.2/dialog/oauth".
@default/OAuthGoogle String "https://accounts.google.com/o/oauth2/auth".
@default/OAuthMicrosoft String "https://login.live.com/oauth20_authorize.srf".
@default/OAuthYahoo String "https://api.login.yahoo.com/oauth2/request_auth".</pre>

dialog->scope_separator: Separator for the scope parameter.
------------
Separator of scopes in the scope parameter for the Login Dialog.

<pre>@values String(1) *.
@default String ",".
@default/OAuthFacebook String ",".
@default/OAuthGoogle String " ".
@default/OAuthMicrosoft String " ".
@default/OAuthYahoo String " ".</pre>

api->base_url: Base URL for the OAuth::api() function.
------------
Unless the $url parameter passed to OAuth::api() is a valid URL, this will be prepended to the URL for all requests.

<pre>@values String(*) *.
@default String "https://graph.facebook.com/v2.1".
@default/OAuthFacebook String "https://graph.facebook.com/v2.2".
@default/OAuthGoogle String "https://www.googleapis.com/oauth2/v2".
@default/OAuthMicrosoft String "https://apis.live.net/v5.0".
@default/OAuthYahoo String "https://social.yahooapis.com/v1".</pre>

api->token_auth: Automatically attach the access token to requests made by OAuth::api().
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
@default/OAuthYahoo Boolean(true).</pre>

requests->{"/oauth/token"}: OAuth 2.0 Token endpoint.
------------
The URL of the token endpoint.  
This is used in the default requests in:
- OAuth::getAccessTokenFromCode();

<pre>@values String(*) *.
@default String "/oauth/token".
@default/OAuthFacebook String "/oauth/access_token".
@default/OAuthGoogle String "https://accounts.google.com/o/oauth2/token".
@default/OAuthMicrosoft String "https://login.live.com/oauth20_token.srf".
@default/OAuthYahoo String "https://api.login.yahoo.com/oauth2/get_token".</pre>

requests->{"/oauth/token/debug"}: URL for debugging access tokens.
------------
The URL of the token endpoint.  
This is used in the default requests in:
- OAuth::validateAccessToken();

<pre>@values String(*) *.
@default String "/oauth/token/debug".
@default/OAuthFacebook String "/debug_token".
@default/OAuthGoogle String "https://accounts.google.com/o/oauth2/token". // The OAuth::validateAccessToken() function is not available for Google yet.
@default/OAuthMicrosoft String "https://login.live.com/oauth20_token.srf". // The OAuth::validateAccessToken() function is not available for Microsoft yet.
@default/OAuthYahoo String "https://api.login.yahoo.com/oauth2/get_token". // The OAuth::validateAccessToken() function is not available for Yahoo yet.</pre>

errors->throw: throw new Exception() on error.
------------
To enable throwing Exceptions on errors set this to true.  
To disable throwing Exceptions on errors set this to false.  
When this is set to false you will have to check OAuth::error for errors, then set OAuth::error to false after the error message has been read and a user-friendly error message has been output.  
Exceptions are still thrown for invalid function parameters even if this is set to false.

<pre>@values Boolean(true|false).
@default Boolean(true).
@default/OAuthFacebook Boolean(true).
@default/OAuthGoogle Boolean(true).
@default/OAuthMicrosoft Boolean(true).
@default/OAuthYahoo Boolean(true).</pre>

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
@default/OAuthYahoo null</pre>
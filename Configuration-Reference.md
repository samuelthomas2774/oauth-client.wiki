Options are stored in OAuth2::options and can be changed when creating the object with the $options array/object, or by calling OAuth2::options($name, $value) after the object has been created.

session_prefix: Prefix for session data.
------------
To disable session data set this to false.  
Set this to any string to enable session data and prepend this string to all variable names.

<pre>@values Boolean false.
@values String *.
@default String "oauth_".
@default/OAuthFacebook String "facebook_".
@default/OAuthGoogle String "google_".
@default/OAuthMicrosoft String "microsoft_".
@default/OAuthYahoo String "yahoo_".
@default/OAuthGitHub String "github_".
@default/OAuthLinkedIn String "linkedin_".
@default/OAuthSpotify String "spotify_".
@default/OAuthAmazon String "amazon_".
@default/OAuthDisqus String "disqus_".
@default/OAuthInstagram String "instagram_".
@default/OAuthST String "st_".
@default/OAuthTeamViewer String "teamviewer_".
@default/OAuthWordPress String "wordpress_".
@default/OAuthEventbrite String "eventbrite_".
@default/OAuthFoursquare String "foursquare_".</pre>

button_colour: Background colour of buttons created by OAuth2::loginButton().
------------
Must be a valid hex, rgb, rgba, hsl or hsla colour or black, gray, white, red, green, blue or transparent.

<pre>@values String "#[a-fA-F0-9]{6}".
@values String "rgb([0-255], [0-255], [0-255])".
@values String "rgba([0-255], [0-255], [0-255], [0-255])".
@values String "hsl([0-255], [0-100]%, [0-100]%)".
@values String "hsla([0-255], [0-100]%, [0-100]%, [0-255])".
@values String "black".
@values String "gray".
@values String "white".
@values String "red".
@values String "green".
@values String "blue".
@values String "transparent".
@default String "rgb(47,71,122)".
@default/OAuthFacebook String "rgb(47,71,122)".
@default/OAuthGoogle String "#dd4b39".
@default/OAuthMicrosoft String "#f65314".
@default/OAuthYahoo String "#400191".
@default/OAuthGitHub String "#999999".
@default/OAuthLinkedIn String "#0077b5".
@default/OAuthSpotify String "#2ebd59".
@default/OAuthAmazon String "#ff9900".
@default/OAuthDisqus String "#2e9fff".
@default/OAuthInstagram String "#3f729b".
@default/OAuthWordPress String "#0087be".
@default/OAuthFoursquare String "#f94877".</pre>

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
@default/OAuthSpotify String "https://accounts.spotify.com/authorize".
@default/OAuthAmazon String "https://www.amazon.com/ap/oa".
@default/OAuthDisqus String "https://disqus.com/api/oauth/2.0/authorize/".
@default/OAuthInstagram String "https://api.instagram.com/oauth/authorize/".
@default/OAuthST String "http://apis.samuelthomas.ml/auth".
@default/OAuthTeamViewer String "https://webapi.teamviewer.com/api/v1/oauth2/authorize".
@default/OAuthWordPress String "https://public-api.wordpress.com/oauth2/authorize".
@default/OAuthEventbrite String "https://www.eventbrite.com/oauth/authorize".
@default/OAuthFoursquare String "https://foursquare.com/oauth2/authorize".</pre>

dialog->scope_separator: Separator for the scope parameter.
------------
Separator of scopes in the scope parameter for the Login Dialog.

<pre>@values String *.
@default String " ".
@default/OAuthFacebook String ",".
@default/OAuthGitHub String ",".
@default/OAuthDisqus String ",".
@default/OAuthTeamViewer String ",".</pre>

api->base_url: Base URL for the OAuth2::api() function.
------------
Unless the $url parameter passed to OAuth2::api() is a valid URL, this will be prepended to the URL for all requests.

<pre>@values String *.
@default String "https://api.mydatastore.com". // **MUST** be changed
@default/OAuthFacebook String "https://graph.facebook.com/v2.3".
@default/OAuthGoogle String "https://www.googleapis.com/oauth2/v2".
@default/OAuthMicrosoft String "https://apis.live.net/v5.0".
@default/OAuthYahoo String "https://social.yahooapis.com/v1".
@default/OAuthGitHub String "https://api.github.com".
@default/OAuthLinkedIn String "https://api.linkedin.com/v1".
@default/OAuthSpotify String "https://api.spotify.com/v1".
@default/OAuthAmazon String "https://api.amazon.com".
@default/OAuthDisqus String "https://disqus.com/api/3.0".
@default/OAuthInstagram String "https://api.instagram.com/v1".
@default/OAuthST String "http://apis.samuelthomas.ml".
@default/OAuthTeamViewer String "https://webapi.teamviewer.com/api/v1".
@default/OAuthWordPress String "https://public-api.wordpress.com/rest/v1".
@default/OAuthEventbrite String "https://www.eventbriteapi.com/v3".
@default/OAuthFoursquare String "https://api.foursquare.com/v2".</pre>

api->token_auth: Automatically attach the access token to requests made by OAuth2::api().
------------
To disable automatically sending an access token set this to false.  
To send the access token in the access_token parameter set this to true or 1.  
To send the access token in the Authorization header set this to 2.

<pre>@values Boolean true|false.
@values Integer 1|2.
@default Boolean true.
@default/OAuthGitHub Boolean false.
@default/OAuthLinkedIn Integer 2.
@default/OAuthSpotify Integer 2.
@default/OAuthAmazon Integer 2.
@default/OAuthDisqus Integer 2.
@default/OAuthTeamViewer Integer 2.
@default/OAuthWordPress Integer 2.
@default/OAuthEventbrite Integer 2.
@default/OAuthFoursquare Boolean false.</pre>

api->headers: An array of default headers for requests made by OAuth2::api().
------------
This should be an associative array of HTTP headers to send with the request.  
Headers set here can be overwritten by adding it to the $headers parameter when creating the request.  
Example: Array("X-Custom-Header" => "Header Value") will add "X-Custom-Header: Header Value" to the request headers.

<pre>@values Array().
@default Array("User-Agent" => "OAuth 2.0 Client https://github.com/samuelthomas2774/oauth-client").
@default/OAuthLinkedIn Array("User-Agent" => "OAuth 2.0 Client https://github.com/samuelthomas2774/oauth-client", "X-Li-Format" => "json").</pre>

api->callback: Function to be exected after the request has been executed.
------------
A function to be executed after a request has been executed.  
The function should accept three parameters:
- Object instanceof OAuth2.
- Object instanceof OAuthRequest.
- cURL.

<pre>@values Function(OAuth2 $oauth, OAuthRequest $request, $curl).
@default null.
@default/OAuthFacebook String "OAuthFacebook::apiCallback".
@default/OAuthSpotify String "OAuthSpotify::apiCallback".</pre>

requests->{"/oauth/token"}: OAuth 2.0 Token endpoint.
------------
The URL of the token endpoint.  
This is used by:
- OAuth2::getAccessTokenFromCode();

<pre>@values String *.
@default String "/oauth/token".
@default/OAuthFacebook String "/oauth/access_token".
@default/OAuthGoogle String "https://accounts.google.com/o/oauth2/token".
@default/OAuthMicrosoft String "https://login.live.com/oauth20_token.srf".
@default/OAuthYahoo String "https://api.login.yahoo.com/oauth2/get_token".
@default/OAuthGitHub String "https://github.com/login/oauth/access_token".
@default/OAuthLinkedIn String "https://www.linkedin.com/uas/oauth2/accessToken".
@default/OAuthSpotify String "https://accounts.spotify.com/api/token".
@default/OAuthAmazon String "/auth/o2/token".
@default/OAuthDisqus String "https://disqus.com/api/oauth/2.0/access_token/".
@default/OAuthInstagram String "https://api.instagram.com/oauth/access_token".
@default/OAuthST String "/auth".
@default/OAuthTeamViewer String "/oauth2/token".
@default/OAuthWordPress String "https://public-api.wordpress.com/oauth2/token".
@default/OAuthEventbrite String "https://www.eventbrite.com/oauth/token".
@default/OAuthFoursquare String "https://foursquare.com/oauth2/access_token".</pre>

requests->{"/oauth/token:response"}: Sets the response type for the OAuth 2.0 Token endpoint.
------------
The Response Type of the token endpoint.  
This is used by:
- OAuth2::getAccessTokenFromCode();
- OAuth2::validateAccessToken();

<pre>@values String "json"|"query"|"xml".
@default String "json".
@default/OAuthFacebook String "query".
@default/OAuthGitHub String "query".</pre>

requests->{"/oauth/token/debug"}: URL for debugging access tokens.
------------
The URL of the token endpoint.  
This is used by:
- OAuth2::validateAccessToken();

__Note__: Only OAuthFacebook, OAuthTeamViewer and OAuthST support this at the moment.

<pre>@values String *.
@default String "/oauth/token/debug".
@default/OAuthFacebook String "/debug_token".
@default/OAuthGoogle String "https://accounts.google.com/o/oauth2/token".
@default/OAuthMicrosoft String "https://login.live.com/oauth20_token.srf".
@default/OAuthYahoo String "https://api.login.yahoo.com/oauth2/get_token".
@default/OAuthGitHub String "https://github.com/login/oauth/access_token".
@default/OAuthLinkedIn String "https://www.linkedin.com/uas/oauth2/accessToken".
@default/OAuthSpotify String "https://accounts.spotify.com/api/token".
@default/OAuthAmazon String "/auth/o2/token".
@default/OAuthDisqus String "https://disqus.com/api/oauth/2.0/access_token/".
@default/OAuthInstagram String "https://api.instagram.com/oauth/access_token".
@default/OAuthST String "/auth/token".
@default/OAuthTeamViewer String "/oauth2/token".
@default/OAuthWordPress String "https://public-api.wordpress.com/oauth2/token".
@default/OAuthEventbrite String "https://www.eventbrite.com/oauth/token".
@default/OAuthFoursquare String "https://foursquare.com/oauth2/access_token".</pre>

errors->throw: throw new Exception() on error.
------------
To enable throwing Exceptions on errors set this to true.  
To disable throwing Exceptions on errors set this to false.  
`$request->execute()` will always return true if the request was successful, and false if not.  
If `$request->execute()` returns false, you will have to check `$oauth->error` or `$request->error` to see details about the error returned from the server.  
Exceptions are still thrown for invalid function parameters even if this is set to false.

<pre>@values Boolean true|false.
@default Boolean true.</pre>

access_token: Set a default access token when creating the object.
------------
__Note:__ This can only be used when creating the object.  
When this is set, the constructor will not search the session data for an access token.  
When an access token is set like this, the access token in the session will not be updated.  
This is useful when the built-in session functionality is disabled.

<pre>@values String *.
@default null.</pre>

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

<pre>@values Integer 1|2.
@values Float 2.1|2.2|2.3.
@default/OAuthFacebook null.</pre>

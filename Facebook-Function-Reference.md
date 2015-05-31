The functions here are unique to the OAuth Facebook class.  
For functions that are available in the OAuth class and all classes extended from it, see Function Reference.  
For functions that are available in the object returned by OAuth::api() (OAuthRequest), see Request Function Reference.

function userProfile(): Fetches the current user's profile.
------------
@param Array $options (Optional): An array of fields you want to request.  
@return void.
```php
try { $user = $oauth->userProfile(); }
catch(Exception $error) { exit("Facebook returned an error: {$error->getMessage()}\n"); }
echo "Your user id: {$user->id}\n";
echo "Your user data: " . print_r($user, true);

```

function profilePicture(): Fetches the URL of the current user's profile picture.
------------
@param Integer $width (Optional): Width of the image in pixels. Default is 50.  
@param Integer $height (Optional): Height of the image in pixels. Default is 50.  
@return Object instanceof stdClass.
```php
try { $picture = $oauth->profilePicture(20, 20); }
catch(Exception $error) { exit("Facebook returned an error: {$error->getMessage()}\n"); }
echo "Your profile picture url: &lt;a href=\"{$picture->url}\"&gt;{$picture->url}&lt;/a&gt;\n";
echo "Your profile picture: {$picture->tag}\n";

```

function permissions(): Returns a list of permissions the user has authorized.
------------
@param Boolean $rearrange (Optional): If false, the response will __not__ be reformatted as an easy-to-use object.  
@return void.
```php
try { $permissions = $oauth->permissions(); }
catch(Exception $error) { exit("Facebook returned an error: {$error->getMessage()}\n"); }
if(isset($permissions->email)) echo "You have &lt;b&gt;{$permissions->email->status}&lt;/b&gt; access to your email address.\n";
if(isset($permissions->publish_actions)) echo "You have &lt;b&gt;{$permissions->publish_actions->status}&lt;/b&gt; access to post to your timeline.\n";

```

function permission(): Checks if a permission has been granted, declined or not asked for.
------------
@param String $permission: The permission to check for.  
@return void.
```php
if($oauth->permission("email")) echo "You have granted access to your email address.\n";
else echo "You have granted access to your email address.\n";

```

function ids(): Fetches the app-scoped ids the user has for other apps linked to the same business.
------------
@param Boolean $rearrange (Optional): If false, the response will __not__ be reformatted as an easy-to-use object.  
@return void.
```php
$app_id_of_my_other_app = 0123456789;
try { $ids = $oauth->ids(); }
catch(Exception $error) { exit("Facebook returned an error: {$error->getMessage()}\n"); }
if(isset($ids->{$app_id_of_my_other_app})) echo "The app-scoped-user-id for the application &lt;b&gt;{$ids->{$app_id_of_my_other_app}->app_name}&lt;/b&gt; is {$ids->{$app_id_of_my_other_app}->user_id}\n";

```

function deauth(): De-authorizes the application or one permission.
------------
@param String $permission: The permission you want to de-authorize. If you don't provide anything here, the application will be de-authorized.  
@return void.
catch(Exception $error) { exit("Facebook returned an error: {$error->getMessage()}\n"); }
```php
if($oauth->deauth("email")) echo "I no longer have access to your email address.\n";
else echo "There was an error removing the email permission. I still have access.\n";

```

function pages(): Fetches a list of Facebook Pages the user manages.
------------
__Note:__ This function requires the manage_pages permission. To ask for the manage_pages permission your use of it will have to be reviewed by Facebook.

@param Boolean $rearrange (Optional): If false, the response will __not__ be reformatted as an easy-to-use object.  
@return void.
```php
try { $pages = $oauth->pages(); }
catch(Exception $error) { exit("Facebook returned an error: {$error->getMessage()}\n"); }
echo "You have " . count($pages) . " Facebook Pages.\n\n";
foreach($pages as $page_id => $page) {
	echo "Page ID: {$page->id}\n";
	echo "Page Name: {$page->id}\n";
	echo "Page Access Token: {$page->access_token}\n";
	echo "Page Access Token Permissions: {$page->permissions}\n";
	echo "Page Category: {$page->id}\n";
	
	$oauth_page = new OAuthFacebook($oauth->app()["id"], $oauth->app()["secret"], Array("access_token" => $page->access_token));
	// You can use the above object to make Graph API requests as the page. When you use a page access token, only the OAuth::api() and OAuth::options() functions will work.
	try { $request = $oauth_page->api("GET", "/{$page->id}"); $request->execute(); }
	catch(Exception $error) { exit("Facebook returned an error: {$error->getMessage()}\n"); }
	echo "API response: {$request->response()}\n\n";
}

```

function post(): Posts $options to the user's timeline.
------------
__Note:__ This function requires the publish_actions permission. To ask for the publish_actions permission your use of it will have to be reviewed by Facebook.

@param Array $options: An array of options for the post. Should contain at least a message property.  
@param Boolean $returnid (Optional): If true, the newly-created post's id will be returned instead of true.  
@return (Boolean|Integer).
```php
try { $post_id = $oauth->post(Array("message" => $_POST["message"])); }
catch(Exception $error) { exit("Facebook returned an error: {$error->getMessage()}\n"); }
if($post_id == false) echo "Success! Post ID is {$post_id}.\n";
else echo "Failed to post to Facebook.\n";

```

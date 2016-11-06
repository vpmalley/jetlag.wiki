This describes how to use Postman for development purposes.

First, get the [Postman Chrome app](https://www.getpostman.com/) and the [Postman interceptor extension in Chrome](https://chrome.google.com/webstore/detail/postman-interceptor/aicmkgpgakddgnaphhhpliifpcfhicfo).

Once you open Postman, click at the top on the Interceptor icon (it looks like a satellite - I find) to turn it on.

I shared [a Postman collection of calls](https://www.getpostman.com/collections/f6bf6fa01335bcb93b76) to be used in the following.

For the following, the DB is populated with fake data, with the DB seeders. Run `php artisan db:seed` to populate the DB. There are multiple users, but there will always be a user with the credentials jetlag@yopmail.com/secret.

# Logging in

## `GET auth/login` to retrieve the token

First we need a token to log in. Execute the request `GET auth/login` and in the response body, find the hidden input of the login form for the `_token` key and copy its value.

## `POST auth/login` to log in
form-data with the key/value pairs:
* _token : the copied value
* email : jetlag@yopmail.com
* password : secret

Then open the POST login request, and paste the value of the token in the form `_token` key/value pair. Execute the request. You should be logged in and redirected to the home page. 

Test you are actually logged in with the following request.

# Display an article REST payload

## `GET api/0.1/articles/{id}`

Display the json payload of an article by trying any article id. Some requests might end up on a page saying you are not authorised to access content, because the rights on articles are randomly generated. Many articles should be accessible.

# CSRF token

Unfortunately, it is not clear how to deal with the CSRF tokens with Postman. So far, the best is to disable the CSRF token check on the Laravel endpoints for development. See [the Laravel doc](https://laravel.com/docs/5.3/csrf) to figure how to disable the checks.

# Upload a picture

## `POST api/0.1/pix/upload`

form-data with the key/value pairs:
* id : the id of the already-created picture (a missing picture will return 404)
* file : the file to upload
* caption : the new caption (optional)

Upload a picture by importing it in the request. The expected json payload of the response should contain the entire picture description, including the newly uploaded picture as the `big_url` ojbect.




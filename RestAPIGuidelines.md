This is a description of how to use REST endpoints.

REST APIs are based on [Laravel Resource Controllers](http://laravel.com/docs/5.1/controllers#restful-resource-controllers). Therefore the following endpoints are available:
// TODO

These endpoints are protected with 2 things:
- cookie to authenticate the user
- another cookie to protect from [CSRF attacks](http://laravel.com/docs/5.1/routing#csrf-protection)

Regarding the structure of nested objects, a choice has been made (so far, if incorrect that might evolve), responses/requests contain the id of nested object (request only if the object is already persisted), in order to correctly set or update the model on the backend side. To update an object, if a value should stay unchanged, no need to add it to the request. But a nested object must have an id if it only should be updated.

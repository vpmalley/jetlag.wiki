# DevGuidelines - Server side #
This doc gathers a few guidelines to make our code homogenous and easier to read. The guidelines may be changed if they are not good.

# Routing
Routing is based mostly on two places: the `app/routes.php` and the Controller classes.

## Routes
All routes should be defined explicitly (i.e. with a path and a method) in the file `app/routes.php`. It links a pair path/method to a controller method (MyController@myMethod). There is no indication of any middleware in this file.

## Controllers
The controllers are classes that extend the base Controller class. They are used to define the behaviour of a group of routes, that make sense together. The constructor should define the middleware associated with this group of routes. Controllers are located in a subfolder of `app/Http/Controllers`

Each method has a role that should stay simple: redirect or determine the right behaviour on conditions like whether the user is authenticated and it is the expected user, then call the right method of another layer to process or gather information, and finally display a view, injecting the right data.
If it is more complex, there is probably a way to move code to some middleware or to another layer.

# Database layer
We use Eloquent models, migrations and seeders. Eloquent models should probably go to the `app/Eloquent` folder and maybe to a subfolder(tbd), migrations and seeders are in `database/migrations` or `database/seeds`.
In case we need to manipulate composite objects (that rely on multiple basic Eloquent models), it is better to create a class in `app/Business` folder (or another, tbd) and then query properly all models and offer a simpler facade to the next layer.

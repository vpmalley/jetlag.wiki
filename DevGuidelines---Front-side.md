# DevGuidelines Front side #

## Angular ##
We use those guidelines for Angular https://github.com/johnpapa/angular-styleguide

When using the RESTful APIs, we should make sure to [handle the CSRF token][1]. Some [stackoverflow question][2] deals with the matter for AngularJS.

### Debugging ###
Not using a decent browser ? Well, you should (and at the moment, that means Chrome or Firefox)

Once you got one, install the [Batarang extension][3] : it provides a set of tools to debug an Angular app from the browser, giving quick access to scope variables, displaying hints and performance metrics.

## Models ##
Following the Angular MVC philosophy, we use [ng-backbone][4] to manage our front-side models and make the CRUD operations as smooth as possible.

[1]: http://laravel.com/docs/5.1/routing#csrf-protection
[2]: http://stackoverflow.com/questions/18336699/how-to-send-csrf-token-inside-angularjs-form-using-laravel-api
[3]: https://github.com/angular/batarang
[4]: http://adrianlee44.github.io/ng-backbone/
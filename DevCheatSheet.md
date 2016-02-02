# DevCheatSheet #
This doc is for homestead but can be useful nonetheless, especially for the artisan commands.

# start vm
To start up the vm, run `vagrant up`. To shut it down (and use it again later ), run `vagrant halt`. To access the vm, one it is up, run `vagrant ssh` or ssh to the displayed ip at startup. 

# access db
In homestead, the DB is set up and named 'homestead'. It is possible to access it (from inside the vm) using the command `mysql -u homestead -p homestead` (i.e. log in as user 'homestead' into db 'homestead' using a password). By default, the password is 'secret'. Once in mysql, useful queries (so far for me) are the SELECT * FROM mytable or DROP IF EXISTS mytable.

# artisan
## deploying the schema
Artisan is actually run quite often to set up the db, when deploying the schema or when testing.
Inside the vm, in the folder that matches /jetlag/Laravel, you can run any `php artisan ...` command that may be useful.
To deploy the schema using the migrations defined (the right way to do it since it is reproducible), run `php artisan migrate`. If you already have the tables set up, run `php artisan migrate:reset` to remove the tables and their content or `php artisan migrate:refresh` to reset and redeploy the tables (with loss of all data).

## filling the tables
Then there are the seeders. A second command fills the tables with dummy data. This is based on Laravel seeders. The command to fill the tables is `php artisan db:seed`. If you run it multiple times it will add new entries. It is very useful but it is also useful to test the website when the tables are empty.

# run the tests
For the server side, go to the Laravel folder and run `phpunit`. No DB setup is necessary.

# class not found error
I often get an error indicating Laravel did not find the class I referenced, even when I included the class with the right namespace, it is defined with the right namespace,  and all this. I usually solve the issue by running `composer dumpautoload` in /jetlag/Laravel  folder.

# Node and npm
Front-side third components are handled with Elixir, meaning we need node and npm running and up-to-date.  
Use `node -v` to check that the version is > 0.10.32 (if not installed,[NodeJS](https://nodejs.org/) website is a good place to start)  
Use `npm install npm -g` to update the version of npm  
Use `npm -v` to check the version is > 2.1.8 ([NPM website](https://www.npmjs.com/))  
Run `npm install` to install all components required by the app (it reads the package.json file)  

# Bower
There are some [bower](http://bower.io/) packages. Run `npm install -g bower` to install it. Run `bower install` to install the packages saved in bower.json.

# Ruby
Also install ruby, for example with `apt-get install ruby` in a homestead vagrant vm.

# Gulp
All the different static resources (JS files, images, LESS stylesheets, fonts,...) are supposed to be in the /resources directory. But the app is actually reading them from /public. The `gulpfile.js`file is made to _compile_ those resources.

It is responsible of concatenating and minifying the JS files, compiling the LESS file into CSS files, and copying the other static resrouces.

To do so: either run the command `gulp` every time you make a change or run `gulp watch` which will watch for the changes by itself (seems buggy on Windows).

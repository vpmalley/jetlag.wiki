# DevCheatSheet #
This doc is for homestead but can be useful nonetheless, especially for the artisan commands.

# Installation

## recommended configuration
* Laravel framework version: 5.1
* Vagrant box: laravel/homestead (`git clone -b 2.0 https://github.com/laravel/homestead.git`, the last versions being for PHP7)
* Virtual machine provider: oracle virtualbox
* PHP version: 5.4

## possible errors

### mcrypt
mcrypt is an encryption library used by the Laravel framework and may not be installed with Homestead. To check that, run `php --info | grep mcrypt`. If no lines are returned, the library is not installed. You will then need to install it by hand by running `sudo apt-get install php5-mcrypt`.

### bootstrap/cache directory error
When running `composer install`, you might encounter an error saying some files are missing in the bootstrap/cache directory. Check your directory tree and if there is no bootstrap/cache directory, create an empty one, re-run `composer` and the error should have gone.

### failed to open stream: Permission denied
Try `sudo composer install`

### 'EPROTO: protocol error, symlink' with npm install
If you're using vagrant on top of Windows, when running `npm install`, you might encounter an `EPROTO: protocol error, symlink...` error. This is because Windows does not know about symlink and you should run `npm install --no-bin-links` instead.

Also check this StackOverflow answer: http://stackoverflow.com/a/33188475/3410584

### Still nothing displayed ?
Check that you've not forgotten to run `gulp` ;-)

### On search: The database file cannot be open

The storage path (returned by `storage_path()`) is not writable by the user. There is an environment variable called SEARCH_INDEX_LOC. If set, this path will be used for storing indices files (and you should create that folder and have the correct rights on it). If not, the storage_path() will be used.

# start vm
To start up the vm, run `vagrant up`. To shut it down (and use it again later ), run `vagrant halt`. To access the vm, one it is up, run `vagrant ssh` or ssh to the displayed ip at startup. 

# access db
In homestead, the DB is set up and named 'homestead'. It is possible to access it (from inside the vm) using the command `mysql -u homestead -p homestead` (i.e. log in as user 'homestead' into db 'homestead' using a password). By default, the password is 'secret'. Once in mysql, useful queries (so far for me) are the SELECT * FROM mytable or DROP IF EXISTS mytable.

Don't forget the `show tables;` query in mySQL which displays all the existing tables.

# artisan
## deploying the schema
Artisan is actually run quite often to set up the db, when deploying the schema or when testing.
Inside the vm, in the folder that matches /jetlag/Laravel, you can run any `php artisan ...` command that may be useful.

- run `php artisan migrate` to deploy the schema using the migrations defined (the right way to do it since it is reproducible)
- run `php artisan migrate:reset` to remove the tables and their content if you already have the tables set up or
- run `php artisan migrate:refresh` to reset and redeploy the tables (with loss of all data).

## filling the tables
Then there are the seeders. A second command fills the tables with dummy data. This is based on Laravel seeders. The command to fill the tables is `php artisan db:seed`. If you run it multiple times it will add new entries. It is very useful but it is also useful to test the website when the tables are empty.

## indexing articles
Search uses the [TNTSearch](https://github.com/teamtnt/tntsearch) library. As many PHP libraries, it is loaded via composer so run `composer install` if not already did. The indexes files are stored in `/home/vagrant/storage/tntsearch` so you need to be sure this directory exists and the application has the right to read/write in it.
Finally, run `php artisan index:articles` to index all the articles. So far, indexation on a new article is not implemented, so the command must be run manually.  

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
Using [Laravel Homestead](https://laravel.com/docs/5.1/homestead) is helpful as an easy-to-setup dev env. Here is the deployment process.

# Recommended configuration
* Laravel framework version: 5.1
* Vagrant box: laravel/homestead (`git clone -b 2.0 https://github.com/laravel/homestead.git`, the last versions being for PHP7)
* Virtual machine provider: oracle virtualbox
* PHP version: 5.4

# Download the environment configuration file
The [`.env`](https://github.com/vpmalley/jetlag/blob/201601-creators/examples/.env) file should be downloaded and placed in the Laravel folder of the repo. This should not be committed.

# Start VM
To start up the vm, run `vagrant up`. To shut it down (and use it again later ), run `vagrant halt`. To access the vm, one it is up, run `vagrant ssh` or ssh to the displayed ip at startup.

You'd better use the [`after.sh`](https://github.com/vpmalley/jetlag/blob/201601-creators/examples/after.sh) script provided to automatically deploy all that is needed, all steps are described in this page. Put that file in the `~/.homestead` folder if you use Linux (or in the folder where the file `Homestead.yaml` is copied when you run `init.sh` at the time of installation).

# Required folders
A cache folder is needed in the bootstrap folder: `mkdir -p /home/vagrant/jetlag/bootstrap/cache`.

# Composer
Composer should be run to retrieve some dependencies: `composer install`

# Node and npm
Front-side third components are handled with Elixir, meaning we need node and npm running and up-to-date.  
Use `node -v` to check that the version is > 0.10.32 (if not installed,[NodeJS](https://nodejs.org/) website is a good place to start)  
Use `npm install npm -g` to update the version of npm  
Use `npm -v` to check the version is > 2.1.8 ([NPM website](https://www.npmjs.com/))  
Run `npm install` to install all components required by the app (it reads the package.json file)  

# Bower
There are some [bower](http://bower.io/) packages. 
* Run `npm install -g bower` to install it. 
* Run `bower install` to install the packages saved in bower.json.

# Ruby
Also install ruby, for example with `apt-get install ruby` in a homestead vagrant VM.

# Gulp
All the different static resources (JS files, images, LESS stylesheets, fonts,...) are supposed to be in the /resources directory. But the app is actually reading them from /public. The `gulpfile.js`file is made to _compile_ those resources. 

It is responsible of concatenating and minifying the JS files, compiling the LESS file into CSS files, and copying the other static resrouces.

Run the command `gulp` every time you make a change or run `gulp watch` which will watch for the changes by itself (seems buggy on Windows).

# Artisan commands
Artisan is actually run quite often to set up the db, when deploying the schema or when testing.
Inside the vm, in the folder that matches /jetlag/Laravel, you can run any `php artisan ...` command that may be useful.

## Genrating an application key
The first time the repository is used, an application key should be generated. Run `php artisan key:generate`.

## Deploying the schema

* Run `php artisan migrate` to deploy the schema using the migrations defined (the right way to do it since it is reproducible)
* Run `php artisan migrate:reset` to remove the tables and their content if you already have the tables set up or
* Run `php artisan migrate:refresh` to reset and redeploy the tables (with loss of all data).

## Populating the tables
Then there are the seeders. A second command fills the tables with dummy data. This is based on Laravel seeders. Run `php artisan db:seed`. If you run it multiple times it will add new entries. It is very useful but it is also useful to test the website when the tables are empty.

## Indexing articles
Search uses the [TNTSearch](https://github.com/teamtnt/tntsearch) library. As many PHP libraries, it is loaded via composer so run `composer install` if not already did. The indexes files are stored in `/home/vagrant/storage/tntsearch` so you need to be sure this directory exists and the application has the right to read/write in it.
Finally, run `php artisan index:articles` to index all the articles. So far, indexation on a new article is not implemented, so the command must be run manually.  

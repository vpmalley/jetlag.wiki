# DevCheatSheet #
This doc is for homestead but can be useful nonetheless, especially for the artisan commands.

# Installation

See the deployment page for installing Laravel Homestead.

## possible errors

### mcrypt
mcrypt is an encryption library used by the Laravel framework and may not be installed with Homestead. To check that, run `php --info | grep mcrypt`. If no lines are returned, the library is not installed. You will then need to install it by hand by running `sudo apt-get install php5-mcrypt`.

### bootstrap/cache directory error
When running `composer install`, you might encounter an error saying some files are missing in the bootstrap/cache directory. Check your directory tree and if there is no bootstrap/cache directory, create an empty one, re-run `composer` and the error should have gone.

### failed to open stream: Permission denied
Try `sudo composer install`

### 'EPROTO: protocol error, symlink' with npm install
If you're using vagrant on top of Windows, when running `npm install`, you might encounter an `EPROTO: protocol error, symlink...` error. This is because Windows does not know about symlink and you should run `npm install --no-bin-links` instead.  
(You will need to delete the node_modules folder and re-run `npm install --no-bin-links` if you run it without the option the first time)

Also check this StackOverflow answer: http://stackoverflow.com/a/33188475/3410584

### Build process
Nothing displayed ?  
You need to run `bower install` to get the front-side libraries, then the gulp task (just run `gulp`) to build the whole thing. Then you should see something after refreshing the page.

### On search: The database file cannot be open

The storage path (returned by `storage_path()`) is not writable by the user. There is an environment variable called SEARCH_INDEX_LOC. If set, this path will be used for storing indices files (and you should create that folder and have the correct rights on it). If not, the storage_path() will be used.

# access db
In homestead, the DB is set up and named 'homestead'. It is possible to access it (from inside the vm) using the command `mysql -u homestead -p homestead` (i.e. log in as user 'homestead' into db 'homestead' using a password). By default, the password is 'secret'. Once in mysql, useful queries (so far for me) are the SELECT * FROM mytable or DROP IF EXISTS mytable.

Don't forget the `show tables;` query in mySQL which displays all the existing tables.

# run the tests
For the server side, go to the Laravel folder and run `phpunit`. No DB setup is necessary.

# class not found error
I often get an error indicating Laravel did not find the class I referenced, even when I included the class with the right namespace, it is defined with the right namespace,  and all this. I usually solve the issue by running `composer dumpautoload` in /jetlag/Laravel  folder.
# Migrations commands

## create migration

`php vendor/bin/phinx  create InitialSetUp -c app/config/config-phinix.php`


## migrate
linux
`php vendor/bin/phinx migrate -c app/config/config-phinix.php`
windows
`cd vendor\bin`
`phinx.bat migrate -c  ../../app/config/config-phinix.php'
## read more 

https://siipo.la/blog/how-to-use-eloquent-orm-migrations-outside-laravel
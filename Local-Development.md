## Requirements

To start developing locally, make sure you have the following softwares:

1. git
1. mysql
1. redis

## Setting up the environment

Once you got everything, you can clone the repo and run `./bin/setup-test.sh` to setup the test environment locally.
If you want to change any of the test environment variables all you need is to create a new file called `config.sh` and add the following to it:

```bash
GIT_BRANCH=trunk # the wordpress version you want to test against
DB_HOST=127.0.0.1
DB_PASS=mysuperpassword # your password, default empty
DB_NAME=yourdatabase # your database name, default `wp_tests`
DB_USER=youruser # your database user, default `root`
```

Creating `config.sh` file is not mandatory, as long as you are using the default values.


What `./bin/setup-test.sh` will do is cloning the wordpress-develop [repository](https://github.com/WordPress/wordpress-develop) to your local hard drive, create a copy from the `wp-tests-config-sample.php` called `wp-tests-config.php` and then change the values to match the one you provided.
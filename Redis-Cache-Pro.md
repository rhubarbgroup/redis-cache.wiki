# Installation

Redis Cache Pro is best installed using Composer.

To do so, you’ll need your organization’s `name` and `token`, which you received via email.

## Authentication

First, you’ll need to authenticate with the following token to access your Composer repository:

```
composer config --global --auth http-basic.rediscachepro.repo.packagist.com token <YOUR-TOKEN>
```

Alternatively, you can put an `auth.json` in your projects’ repository:

```json
{
    "http-basic": {
        "rediscachepro.repo.packagist.com": {
            "username": "token",
            "password": "<YOUR-TOKEN>"
        }
    }
}
```

You may also use the `COMPOSER_AUTH` environment variable:

```
{"http-basic": {"rediscachepro.repo.packagist.com": {"username": "token", "password": "<YOUR-TOKEN>"}}}
```

## Repository & Package

Next, add your organization’s own repository to your projects’ `composer.json` file:

```json
{
    "repositories": [
        {"type": "composer", "url": "https://rediscachepro.repo.packagist.com/<YOUR-ORG>/"}
    ]
}
```

Then install the composer package:

```
composer require tillkruss/redis-cache-pro
```

## Configuration

Now you’ll need to set up your configuration, for more details see the configuration guide in `vendor/tillkruss/redis-cache-pro/docs/configuration.md`

## Activation

Finally, let’s activate the plugin and enable the object cache dropin.

```
wp plugin activate redis-cache-pro
wp redis enable
```

If WP CLI isn’t available, you activate the plugin through your WordPress dashboard
and copy the `stubs/object-cache.php` into your `wp-content/` directory by hand.

Then make sure everything works by calling `wp redis info`.

If your site doesn’t load, give it a quick `wp cache flush` call.

If it does... congratulations! 🚀🎉
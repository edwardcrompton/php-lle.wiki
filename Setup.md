1. Clone this repository. E.g. `git clone git@github.com:edwardcrompton/php-lle.git`
2. Start sail. `sail up -d`
3. Install composer dependencies. `sail composer install`
4. Run the database installation. `sail artisan migrate:fresh`

## Initialising Laravel with Lando

https://docs.lando.dev/laravel/getting-started.html

```
# Initialize a laravel recipe
lando init \
  --source cwd \
  --recipe laravel \
  --webroot app/public \
  --name my-first-laravel-app

# Install laravel
lando ssh -c "composer global require laravel/installer && laravel new app"

# Start it up
lando start

# List information about this app.
lando info
```

## Initialising Laravel with Sail

I decided to experiment with Sail as it seems to be built explicitly for Laravel. 

https://laravel.com/docs/10.x#getting-started-on-macos

```
curl -s "https://laravel.build/example-app" | bash
```
```
cd example-app
```

## Possible hosting and deployment pipeline

https://forge.laravel.com/#pricing

https://github.com/marketplace/actions/laravel-forge-deploy-action

## Open Street Map API integration

https://github.com/jbohme/nominatim-laravel

## xDebug

xDebug is configured in Sail and configuration is included in the codebase for for VSCodium at `.vscode/launch.json`.

1. Run Sail: `sail up -d`
2. Set a break point in VSCodium
3. In the browser enable debugging via the [xdebug plugin](https://addons.mozilla.org/en-US/firefox/addon/xdebug-helper-for-firefox/)
4. Start listening for a connection in VSCodium by pressing F5.
5. Navigate to the page in the browser that will trigger the breakpoint you set.
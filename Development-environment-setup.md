## First time setup

1. Clone this repository. E.g. `git clone git@github.com:edwardcrompton/php-lle.git`
2. `git checkout develop`
3. Start sail. `sail up -d`
4. Install composer dependencies. `sail composer install`
5. Run the database installation. `sail artisan migrate:fresh`

## Subsequent set up

1. Start sail. `sail up -d`
2. Go to: `http://localhost/audio/list`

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
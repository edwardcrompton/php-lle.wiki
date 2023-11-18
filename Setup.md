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
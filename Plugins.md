Ultimate guide about omega plugins

# Getting started

You can use this template [omega-plugin-skeleton](https://github.com/rohsyl/omega-plugin-skeleton) to create your plugin.

Then go though all the files and replace the `[PluginName]` string by the name of your template. You can also update the namespace in the composer.json and in all `.php` files.

Files to check : 
- README.md
- composer.json
- src/ServiceProvider
- src/Plugin.php
- src/Http/Controllers/*
- routes/web.php

# Service Provider

The service provider `src/ServiceProvider.php` is the entry point of your plugin.

In this class you will register your laravel package (see `configurePackage` method) and also the omega plugin (see `packageBooted` method).

```php
<?php
namespace rohsyl\OmegaPlugin\[PluginName];

use rohsyl\OmegaCore\Utils\Common\Facades\Plugin as PluginManager;
use Spatie\LaravelPackageTools\Package;
use Spatie\LaravelPackageTools\PackageServiceProvider;
use Spatie\LaravelPackageTools\Commands\InstallCommand;

class ServiceProvider extends PackageServiceProvider
{

    public function configurePackage(Package $package): void
    {
        /*
         * This class is a Package Service Provider
         *
         * More info: https://github.com/spatie/laravel-package-tools
         */
        $package
            ->name('[PluginName]')
            ->hasConfigFile('[PluginName]')
            ->hasViews('omega-plugin-[PluginName]')
            ->hasRoute('web')
            ->hasMigrations([
                // list migration files here
            ])
            ;
    }

    public function packageBooted()
    {
        PluginManager::register(new Plugin());
    }
}
```

# Plugin definition

# Migrations

# Models

# Routes

# Controllers

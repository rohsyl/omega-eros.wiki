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

```
composer install
```

# Service Provider

The service provider `src/ServiceProvider.php` is the entry point of your plugin.

In this class you will register your laravel package (see `configurePackage` method) and also one or many omega plugin(s) (see `packageBooted` method).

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

## Package configuration

In the package configuration method you will be able to setup the package using the [laravel-package-tools](https://github.com/spatie/laravel-package-tools) by Spatie.

## Plugin register

You can use the `PluginManager::register(Plugin $plugin)` method to register one or many plugins to Omega.

See **Pluign definiton** for more details on the class to implements to define a plugin.

# Plugin definition

The `rohsyl\OmegaCore\Utils\Common\Plugin\Plugin` class will help defining features of the plugin.

## name

Set the name of you plugin

```
const NAME = '[PluginName]';
```

## install

The install method is called during the installation of a plugin.

```php
public function install() : bool {

    // add any things you want to do during the installation.

    // Artisan::call('migrate');
    // ...

    return true;
}
```

## uninstall

The uninstall method is called a plugin is removed.

```php
public function uninstall() : bool {

    // ...
    return true;
}
```

## makeForm

The makeForm method allow you to create a new form.

```php
$this->makeForm(function(PluginFormFactory $builder) {
    $builder->form('[title]', true, true);
    // ...
});
```

## overController

This method must return the name of the OvertController. It's the controller that is called to render the plugin in the public part of the website.

## adminLink

This method let your set up an entry url for the admin panel.

# Migrations

You can add migrations files in the `database/migrations` directory the same way you do in your standard laravel app.

Then you need to register it in the `ServiceProvider` in the `hasMigrations` method

```php
    public function configurePackage(Package $package): void
    {

        $package
            // ...
            ->hasMigrations([
                // list migration files here
                // ...
            ])
            ;
    }
```

# Models

You can create and put your models in the `src/Models` directory

# Routes

Routes must be set uo in the routes/web.php file. You can either set admin routes or public routes. 


```php
<?php

use Illuminate\Support\Facades\Route;

use rohsyl\OmegaPlugin\[PluginName]\Http\Controllers\Admin\PluginController;

Route::prefix('admin/plugins/[PluginName]')->group(function() {

    Route::get('/', [PluginController::class, 'index']);

});
```
# Controllers

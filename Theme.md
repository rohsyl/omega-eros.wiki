Ultimate guide about omega theme.

# Use a theme

How to define the theme in use.

Theme in use is defined in the `AppServiceProvider` !

Edit `App\Providers\AppServiceProvider`

```
// ...
public function register()
{
    OmegaTheme::setThemePath(resource_path() . '/theme/main');
    OmegaTheme::setInstallerPath('install/install.php');
    OmegaTheme::setTemplateRegisterPath('template/register.php');

    // ...
}
// ...
```

You will have to use the `OmegaTheme` facade to configure the theme.

- First, call the `OmegaTheme::setThemePath` method and provide the **absolute** path to the theme directory (usually you put your theme in the `resources` directory as follow : `/resources/theme/[your-theme-name]`

- You **must **set the path to the installer file of the theme by calling the `OmegaTheme::setInstallerPath` method and pass the **relative** path of your theme installer file (usually `install/install.php`)

- You **can** set the path to the template register file by calling the `OmegaTheme::setTemplateRegisterPath` method and pass the **relative** path of the file (usually `template/register.php`)

- You `can` set the path to the function file by calling the `OmegaTheme::setFunctionPath` method and pass the **relative** path of the file (usually `functions.php`)

Your theme is now fully configured and ready te be installed in Omega.

Install the theme : 
```
php artisan omega:theme-install
```

# Create a theme

In this section, you will learn how to create a theme for Omega

First, you have to choose a name for your theme (slugified).

In this guide, we will name our theme `eros`.

> Don't forget to replace every occurence of `eros` by the name of your theme.

## Directory

You need to create a directory called `eros` in the `/resources/theme` directory.

## Hierarchy

Then you will have to create the following files and directories.

```
/resources/theme/eros
        /assets
            /css
            /js
            /img
        /template
            /register.php
        /install
            /install.php
        /functions.php
        /header.blade.php
        /index.blade.php
        /footer.blade.php
```

> You will had to put all your assets (js and css) in the assets directory. (Mandatory)

## Installer
This file allow you give all information to the theme installer and do action after the installation of the theme.
```
<?php
use rohsyl\OmegaCore\Utils\Overt\Theme\Installer\Installer;
use rohsyl\OmegaCore\Utils\Overt\Theme\ThemeManager;
/**
 * @return Installer
 */
return Installer::For('eros')
    ->set([
        'title' => 'Eros theme',
        'description' => 'A clean theme for Omega !',
        'website' => 'https://www.eros-theme.com',
        'colors' => ['#000000', '#ffffff', '#a6a6a6']
    ])
    ->postInstall(function(ThemeManager $themeManager){
        $themeManager->widgetArea()->create('footer');
        $themeManager->widgetArea()->create('sidebar');
    });

```
> Replace `eros` with the name of your theme.

here you can set all data about your theme (title, descriptions, colors, ...

The `postInstall` method is called after the theme is installed. You can put any code you want in there. It's also used to create the `WidgetArea` (see the WidgetArea section below). The `postInstall()` method is optional.

## Views

You need to set the content of 3 views (header, index, footer)

### Header

Here is an exemple :

```
@php
    use rohsyl\OmegaCore\Utils\Overt\Facades\Entity;
    use rohsyl\OmegaCore\Utils\Common\Facades\OmegaUtils;
@endphp
<!DOCTYPE HTML>

<html lang="{{ Entity::LocaleSlug() }}">
<head>

    <title>{{ Entity::Site()->name }} - {{ Entity::Page()->title }}</title>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    {!! OmegaUtils::renderMeta() !!}

    <!-- Styles -->
    <link href="{{ theme_asset('css/main.css') }}" rel="stylesheet"/>

    <!-- Scripts -->
    <script src="{{ theme_asset('js/jquery.min.js') }}"></script>
    <script src="{{ theme_asset('js/jquery.scrollex.min.js') }}"></script>
    <script src="{{ theme_asset('js/skel.min.js') }}"></script>
    <script src="{{ theme_asset('js/util.js') }}"></script>
    <script src="{{ theme_asset('js/main.js') }}"></script>
    {!! OmegaUtils::renderDependencies() !!}
</head>
```

> You can change everything in this file to match your needs.

### Index

TODO

### Footer

TODO

# Component template

You can override the view of any component !

In your file `/template/register.php`, add the following code :
```
<?php
use rohsyl\OmegaCore\Utils\Overt\Theme\Component\Template;

/**
 * @var Template
 */
return Template::For('templated-hielo')
    ->registerComponentTemplateView('text', 'display', '1.0.0', 'theme::template.text.textSuperStylish', 'Text on 3 column')
    ;
```

For each view you want to add a template, chain call the method `registerComponentTemplateView` with the following parameters : 
1. the name of the plugin
2. the name of the view (in the plugin code), by default it's display
3. the version of the plugin when you created the view
4. the new view 
5. the label that will be displayed in the admin ui

# Usefull commands

Install the active theme
```
php artisan omega:theme-install
```

Re-install the active theme
```
php artisan omega:theme-install --reinstall
```

Uninstall the active theme
```
php artisan omega:theme-install --uninstall
```

Publish theme assets
```
php artisan omega:theme-publish
```
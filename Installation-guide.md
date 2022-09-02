In this section, you will find all informations about the installation, the migration and the update of Omega-Eros

# Installation

## Requirement

Omega-Eros use laravel 9.0, you must check out the requirement of [laravel](https://laravel.com/docs/9.x/deployment#server-requirements)

## Install

Install php dependencies
```
composer install
```

Install css/js dependencies
```
npm install
```

Compile css/js assets

- For development
```
npm run dev
```
- For production
```
npm run prod
```

Create a database

Configure `.env`

- Copy and rename the ´.env.exemple´ to ´.env´
- Edit the ´.env´
- Set database connection informations
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=omega-eros
DB_USERNAME=user
DB_PASSWORD=password
```

- Save the file

Generate Laravel App Key
```
php artisan key:generate
```

Publish omega files (config and assets)
```
php artisan vendor:publish --provider="rohsyl\OmegaCore\ServiceProvider" --force
```

As now everything about laravel is ready, we can install start the installation

- Launch your browser and navigate to the URL that point to your Omega instance.
- You will be redirected to the installation page
- Follow the easy step and finally click on the "Install" button.
- Wait...
- You will be redirected to the login page for the back-office
- Login with the informations you provided during the installation
- Now Omega is installed

## Setting up your website

> Here is some steps to follow after a fresh installation of 

- Configure or set theme
- Create some pages
- Create menus
## First step of application building - models

> :warning: Models generation is not covered by this package, but to keep all documentation to scaffold our application in one place, instructions to generate models placed here

One of convenient package to generate models by existing database structure is [reliese/laravel](https://github.com/reliese/laravel). You can find all installation, configuration and usage instructions on project's page, here is most common details.

## Installation

+ Install as dev-dependency because we need this package during development only
+ Install dev-master version because this package have cool features ([1](https://github.com/reliese/laravel/pull/68), [2](https://github.com/reliese/laravel/pull/76), [3](https://github.com/reliese/laravel/pull/74)) that are not published yet
```bash
$ composer require reliese/laravel:dev-master --dev
```

For Laravel 5.5+ package auto discovery is configured. See [instructions](https://github.com/reliese/laravel#configuration-for-local-environment-only) how to register service provider if you have Laravel 5.4 version or below

## Configuration

Publish config with

```bash
$ php artisan vendor:publish --tag=reliese-models
```
Configuration is well documented and we'll do not spend time to explain each parameter, but here is basic configuration keys that we need to change (:gear:):

``` php
    // Parent class for generated models
    'parent' => \Illuminate\Database\Eloquent\Model::class,
    // Generate model methods with camelCased names
    'snake_attributes' => false,
    // Generate constants with attribute names
    'with_property_constants' => true,
```

> :information_source: See [[constants advantages|Advantages-of-constants-with-attribute-names]] with explanation why we ~~should~~ can use constants with attribute names

## Usage

To generate **User** model based on **users** table (singular form of table name is used for model name):

```bash
$ php artisan code:models --table=users
```

To generate models for each table in database:

```bash
$ php artisan code:models
```

***

## Next step

Cool, right? Now, when all our models are ready, let's start working on interaction with user during [[API routes >>>|API-routes]]
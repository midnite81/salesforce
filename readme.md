# Salesforce Wrapper for Laravel

[![Latest Stable Version](https://poser.pugx.org/midnite81/salesforce/version)](https://packagist.org/packages/midnite81/salesforce) [![Total Downloads](https://poser.pugx.org/midnite81/salesforce/downloads)](https://packagist.org/packages/midnite81/salesforce) [![Licence](https://poser.pugx.org/midnite81/salesforce/license.svg)](https://packagist.org/packages/midnite81/salesforce)

Map Salesforce objects to PHP models and retrieve records by their Salesforce IDs.

## Installation

Version 2 requires Laravel and Guzzle `^7.19.1`. Composer resolves the compatible versions for your application.

```bash
composer require "midnite81/salesforce:^2.0"
```

Laravel package discovery registers `Midnite81\Salesforce\SalesforceServiceProvider`. Register it manually if discovery is disabled, then publish the [configuration](config/midnite-salesforce.php).

```bash
php artisan vendor:publish --provider="Midnite81\Salesforce\SalesforceServiceProvider"
```

## Configure a connection

In `config/midnite-salesforce.php`, the selected environment defaults to `development`. Set `SALESFORCE_ENVIRONMENT` to `production` to select the production settings. Use the `DEVELOPMENT_SF_` prefix for development and `LIVE_SF_` for production.

| Setting after the prefix | Value |
| --- | --- |
| `BASE_URL` | Your Salesforce instance URL without a trailing slash. |
| `CONSUMER_KEY`, `CONSUMER_SECRET` | Credentials for the Salesforce application. |
| `USERNAME`, `PASSWORD` | The account username and the Base64-encoded password expected by the token command. |
| `SOBJECTS_QUERY`, `SOQL_QUERY` | Relative paths for object and query requests. Check that both use an API version supported by your organisation. |

**Keep credentials private.** Base64 is reversible. The token command writes the OAuth response to `storage/output.json`. Restrict access to that file and exclude it from source control. Both environments use the same file, so requesting a new token replaces the previous one.

## Retrieve a record

The [token command](src/Commands/GetToken.php) uses the OAuth password grant. Confirm that your Salesforce application permits this flow before running it.

```bash
php artisan salesforce:get-token
```

Extend the package model and set `$object` to the Salesforce API name. Pass an existing record ID to `find()`.

```php
use Midnite81\Salesforce\Model\Model;

class Account extends Model
{
    protected $object = 'Account';
}

$account = Account::find($accountId);
```

## Upgrading from 1.x

Version 2 replaces Guzzle 6 with Guzzle 7. Check any direct Guzzle constraints and custom client bindings before upgrading. GET requests without headers now pass an empty options array to Guzzle.

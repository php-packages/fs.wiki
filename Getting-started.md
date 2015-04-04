# Getting started with Fs

## Installation

Run in your project's directory:

```shell
composer require php-packages/fs
# or
./composer.phar require php-packages/fs
```

## Basic usage

### Introducing `path` function

```php
path('foo'); # => an instance of PhpPackages\Fs\Path
(string) path('foo') === path('foo')->path() === 'foo'; # => true
path(path('foo'))->path(); # => returns 'foo'
```

### Introducing `ds` function

```php
ds(); # => returns DIRECTORY_SEPARATOR value
ds('foo', 'bar', 'baz'); # => equal to implode(ds(), ['foo', 'bar', 'baz'])
```
# Class File

## How to initialize

```php
path('foo')->asFile(); # => new PhpPackages\Fs\File('foo')
```

## API

### `bool isEmpty()`

```php
path('foo')->asFile()->isEmpty(); # => true, file doesn't exist/isn't readable
path('bar')->asFile()->isEmpty(); # => true, file is empty
path('baz')->asFile()->isEmpty(); # => false
```

### `string|null read()`

```php
path('foo')->asFile()->read(); # => NULL, file is not readable
path('bar')->asFile()->read(); # => 'some string'
```

### `bool|mixed load()`

```php
path('foo')->asFile()->load(); # => false, file is not readable
path('bar')->asFile()->load(); # => mixed?
```

### `bool rewrite(string $contents)`

```php
path('foo')->asFile()->rewrite('something'); # => (boolean value)
```

### `bool truncate()`

```php
path('foo')->asFile()->truncate(); # => true
```

### `bool prepend(string $contents)`

Method *append* is also available.

```php
path('foo')->asFile()->prepend('something'); # => true|false
```

### `bool remove()`

```php
path('foo')->asFile()->remove(); # => false, file is not readable
path('bar')->asFile()->remove(); # => true, file was removed
```

### `bool copyTo(string|Path $path)`

### `bool moveTo(string|Path $path)`

### `array lines()`

```php
path(uniqid())->asFile()->lines(); # => []
path('foo')->asFile()->lines(); # => [...]
```

### `int|mixed size(callable|null $callback = null)`

```php
path('foo')->asFile()->size(); # => for example, 1024
path('bar')->asFile()->size(function($size) { return $size / 1024; }); # => for example, 1
```

### `bool contains(string $something)`

```php
path('foo')->asFile()->contains('something'); # => boolean value, see strpos function
```

### `string|int|null lastModified(string|null $format = null)`

```php
path('foo')->asFile()->lastModified('Y-m-d H:i:s'); # => string in given format
path('foo')->asFile()->lastModified(); # => UNIX timestamp
```

### `bool matches(string $regex)`

```php
path('foo')->asFile()->matches('/some regex/'); # => boolean value, see preg_match
```

### `array search(string $regex)`

```php
path('foo')->asFile()->search('/some regex/'); # => array of matches, see preg_match_all
```
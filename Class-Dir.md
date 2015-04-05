# Class Dir

## How to initialize

```php
path('foo')->asDir(); # => new PhpPackages\Fs\Dir('foo')
```

## API

All instances are *traversable* via *foreach*:

```php
foreach (path('foo')->asDir() as $file) {
  echo $file, PHP_EOL;
}
```

### `bool isEmpty()`

```php
path(uniqid())->asDir()->isEmpty(); # => true, directory doesn't exist
path('foo')->asDir()->isEmpty(); # => true, no items
path('bar')->asDir()->isEmpty(); # => false, exists and contains 1+ items
```

### `bool make()`

```php
path('foo')->asDir()->make(); # => true
path('foo')->asDir()->make(); # => false, already exists
```

### `bool contains(string|Path $path)`

```php
path('foo')->asDir()->contains(path('bar')); # => item 'bar' is not in 'foo' directory
path('foo')->asDir()->contains('baz'); # => true
```

### `Path|null item(string|Path $path)`

```php
path('foo')->asDir()->item(path('bar')); # => NULL, no such item
path('foo')->asDir()->item('baz')->path(); # => ds('foo', 'baz')
```

### `array all(callable|null $filter = null, bool $fullPath = false)`

```php
path('foo')->asDir()->all(function(SplFileInfo $item) {
  return /* ..... */;
}, true); # => [....]
```

### `array files(bool $fullPath = false)`

```php
path('foo')->asDir()->files(); # => [...]
```

### `array dirs(bool $fullPath = false)`

```php
path('foo')->asDir()->dirs(true); # => [..]
```

### `bool remove(bool $force = false)`

```php
path('foo')->asDir()->remove(); # => true, that was an empty directory
path('bar')->asDir()->remove(); # => false, some items are present
path('bar')->asDir()->remove(true); # => true, all items were removed beforehand
```

### `bool copyTo(string|Path $path)`

Method *copyFrom* is also available.

```php
path('foo')->asDir()->copyTo(path('bar')); # => true|false
```

### `bool moveTo(string|Path $path)`

```php
path('foo')->asDir()->moveTo('bar'); # => true|false
```
# Class Path

## How to initialize

```php
path('value'); # => an instance of PhpPackages\Fs\Path
```

## API

### `string path()`

```php
path('foo')->path(); # => 'foo'
```

### `string short()`

```php
path('foo')->short(); # => 'foo'
path(ds('foo', 'bar'))->short(); # => 'bar'
```

### `Path shorten()`

```php
path(ds('foo', 'bar', 'baz'))->shorten()->path(); # => 'baz'
```

### `bool isAbsolute()`

```php
path('foo')->isAbsolute(); # => false
path(ds() . 'foo')->isAbsolute(); # => true
```

### `bool isRelative()`

```php
path('foo')->isRelative(); # => true
path(ds() . 'foo')->isRelative(); # => false
```

### `array parts()`

```php
path(ds('foo', 'bar', 'baz'))->parts(); # => ['foo', 'bar', 'baz']
```

### `string skipName()`

```php
path('foo')->skipName(); # => 'foo'
path(ds('foo', 'bar'))->skipName(); # => 'foo'
```

### `File asFile()`

```php
path('foo')->asFile(); # => new PhpPackages\Fs\File('foo')
```

### `bool isFile()`

```php
path(__FILE__)->isFile(); # => true
path(uniqid())->isFile(); # => false
```

### `Dir asDir()`

```php
path('foo')->asDir(); # => new PhpPackages\Fs\Dir('foo')
```

### `bool isDir()`

```php
path(__DIR__)->isDir(); # => true
path(uniqid())->isDir(); # => false
```

### `bool isReadable()`

```php
path(uniqid())->isReadable(); # => false
path(__FILE__)->isReadable(); # => true
```

### `Path join(Path|string $path)`

```php
path('foo' . ds())->join('bar')->path(); # => ds('foo', 'bar')
path('foo')->join(path('bar')->join('baz'))->path(); # => ds('foo', 'bar', 'baz')
```

### `object full(Path|string|null $path)`

```php
path('foo')->full()->path(); # => ds(getcwd(), 'foo')
path('foo')->full(ds() . 'bar')->path(); # => ds() . ds('bar', 'foo')
path(ds() . 'foo')->full(path('bar'))->path(); # => ds() . 'foo'
```

### `Path resolve()`

```php
path(ds('foo', '.'))->resolve()->path(); # => 'foo'
```

### `Path replica()`

```php
path('foo')->replica()->path(); # => 'foo'
# but path('foo') !== path('foo')->replica()
```
## PSR 17 Factories

Namespace

```php
Shieldon\Psr17\UriFactory
```

### UriFactory

- [createUri](https://github.com/terrylinooo/psr-http/wiki/UriFactory:-createUri-Example)
- [::fromGlobal](https://github.com/terrylinooo/psr-http/wiki/UriFactory:-fromGlobal-Example)  `(Non-PSR)`

#### __construct

None

#### createUri(`$uri`)

- ***param*** `string` uri `= ""` *The URI to parse.*
- ***return*** `UriInterface`

Example:

```php
$uriFactory = new UriFactory;
$uri = $uriFactory->createUri();
```

#### ::fromGlobal()

 `(Non-PSR)`

- ***return*** `UriInterface`
Examples:

```php
$uri = UriFactory::fromGlobal();
```
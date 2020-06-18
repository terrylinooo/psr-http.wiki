## PSR 17 Factories

### UriFactory

- createUri
- ::fromGlobal  `(Non-PSR)`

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
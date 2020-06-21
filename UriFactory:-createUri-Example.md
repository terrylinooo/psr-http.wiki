## Shieldon\Psr17\\[UriFactory](https://github.com/terrylinooo/psr-http/wiki/PSR-17:-UriFactory-Example)

### createUri(`$uri`)

- ***param*** `string` uri `= ""` *The URI to parse.*
- ***return*** `UriInterface`

Example:

```php
$uriFactory = new UriFactory;
$uri = $uriFactory->createUri();
```
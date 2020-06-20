## Shieldon\Psr7\\[Uri](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Uri-Example)

### withScheme(`$scheme`)

Return an instance with the specified scheme.

- ***param*** `string` scheme `*` *The scheme to use with the new instance.*
- ***return*** `static`

Example:

```php
echo $uri->getScheme();
// Outputs: https

$url = $uri->withScheme('http');

echo $uri->getScheme();
// Outputs: http
```
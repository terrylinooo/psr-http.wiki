## Shieldon\Psr7\\[Uri](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Uri-Example)

### withPort(`$port`)

Return an instance with the specified port.

- ***param*** `int|null` port `*` *The port to use with the new instance; a null value removes the port information.*
- ***return*** `static`

Example:

```php
echo $uri->getPort();
// Outputs: 8888

$uri = $uri->withPort(443);
echo $uri->getPort();
// Outputs: 443

$uri = $uri->withPort(null);
echo $uri->getPort();
// Outputs:
```
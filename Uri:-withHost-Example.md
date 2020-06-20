## Shieldon\Psr7\\[Uri](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Uri-Example)

### withHost(`$host`)

Return an instance with the specified host.

- ***param*** `string` host `*` *The hostname to use with the new instance.*
- ***return*** `static`

Example:

```php
echo $uri->getHost();
// Outputs: example.com

$url = $uri->withHost('terryl.in');

echo $uri->getHost();
// Outputs: terryl.in
```
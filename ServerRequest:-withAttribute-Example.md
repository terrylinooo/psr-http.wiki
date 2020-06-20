## Shieldon\Psr7\\[ServerRequest](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-ServerRequest-Example)

Extends [Request](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Request-Example).

### withAttribute(`$name`, `$value`)

Return an instance with the specified derived request attribute.

- ***param*** `string` name `*` *The attribute name.*
- ***param*** `mixed` value `*` *The value of the attribute.*
- ***return*** `static`

Example:

```php
$serverRequest = $serverRequest->withAttribute('ip_address', '19.89.6.4');
$ip = $serverRequest->getAttribute('ip_address');

echo $ip
// Outputs: 19.89.6.4
```
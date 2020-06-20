## Shieldon\Psr7\\[ServerRequest](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-ServerRequest-Example)

Extends [Request](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Request-Example).

### withCookieParams(`$cookies`)

Return an instance with the specified cookies.

- ***param*** `array` cookies `*` *Array of key/value pairs representing cookies.*
- ***return*** `static`

Example:

```php
$serverRequests = $serverRequests->withCookieParams([
    'foo' => 'baz',
    'yes' => 'I do',
]);

$cookieParams = $serverRequests->getCookieParams();

print(print_r($cookieParams, true));

/* Outputs:

    Array
    (
        [foo] => baz
        [yes] => I do
    )

*/
```
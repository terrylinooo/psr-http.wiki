## Shieldon\Psr7\\[ServerRequest](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-ServerRequest-Example)

Extends [Request](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Request-Example).

### getCookieParams()

- ***return*** `array`

Example:

```php
$cookieParams = $serverRequests->getCookieParams();

print(print_r($cookieParams, true));

/* Outputs:

    Array
    (
        [foo] => bar
    )

*/
```
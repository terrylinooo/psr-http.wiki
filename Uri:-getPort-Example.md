## Shieldon\Psr7\\[Uri](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Uri-Example)

### getPort()

Retrieve the port component of the URI.

- ***return*** `int|null`

Example:

```php
$uri = new \Shieldon\Psr7\Uri(
    'https://terry:1234@example.com:8888/phpMyAdmin/'
);

echo $uri->getPort();
// Outputs: 8888
```
## Shieldon\Psr7\\[Uri](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Uri-Example)

### getUserInfo()

Retrieve the user information component of the URI.

- ***return*** `string`

Example:

```php
$uri = new \Shieldon\Psr7\Uri(
    'https://terry:1234@example.com:8888/phpMyAdmin/'
);

echo $uri->getUserInfo();
// Outputs: terry:1234
```
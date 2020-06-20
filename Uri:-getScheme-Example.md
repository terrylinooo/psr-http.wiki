## Shieldon\Psr7\\[Uri](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Uri-Example)

### getScheme()

Retrieve the scheme component of the URI.

- ***return*** `string`

Example:

```php
$uri = new \Shieldon\Psr7\Uri(
    'https://www.example.com'
);
echo $uri->getScheme();
// Outputs: https
```
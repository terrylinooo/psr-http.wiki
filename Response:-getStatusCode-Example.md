## Shieldon\Psr7\Message\\[Response](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Response-Example)

Extends [Message](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Message-Example).

### getStatusCode()

Gets the response status code.

- ***return*** `int`

Example:
```php
$statusCode = $response->getStatusCode();

echo $statusCode
// Outputs: 200
```
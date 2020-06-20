## Shieldon\Psr7\Message\\[Response](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Response-Example)

Extends [Message](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Message-Example).

### getReasonPhrase()

Gets the response reason phrase associated with the status code.

- ***return*** `string`

Example:

```php
$reasonPhrase = $response->getReasonPhrase();

echo $reasonPhrase
// Outputs: OK
```

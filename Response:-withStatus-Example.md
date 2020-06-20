## Shieldon\Psr7\Message\\[Response](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Response-Example)

Extends [Message](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Message-Example).

### withStatus(`$code`, `$reasonPhrase`)

Return an instance with the specified status code and, optionally, reason phrase.

- ***param*** `string` code `*` *The 3-digit integer result code to set.*
- ***param*** `string` reasonPhrase `= ""` *The reason phrase to use with the provided status code*
- ***return*** `static`

Example:

```php
$response = $response->withStatus(599, 'Something went wrong.');

echo $response->getStatusCode();
// Outputs: 599

echo $response->getReasonPhrase();
// Outputs: Something went wrong.
```
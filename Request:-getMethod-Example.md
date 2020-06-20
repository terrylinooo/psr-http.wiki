## Shieldon\Psr7\\[Request](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Request-Example)

Extends [Message](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Message-Example).

### getMethod()

Retrieves the HTTP method of the request.

- ***return*** `string`

Example:

```php
echo $request->getMethod();
// Outputs: GET
```
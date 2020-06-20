## Shieldon\Psr7\\[Request](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Request-Example)

Extends [Message](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Message-Example).

### getMethod()

Return an instance with the provided HTTP method.

- ***return*** `string`

Example:

```php
echo $request->getMethod();
// Outputs: GET
```
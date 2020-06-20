## Shieldon\Psr7\\[Request](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Request-Example)

Extends [Message](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Message-Example).

### withMethod(`$method`)

Return an instance with the provided HTTP method.

- ***param*** `string` method `*` *Case-sensitive method.*
- ***return*** `static`

Example:

```php
$request = $request->withMethod('POST');
echo $request->getMethod();
// Outputs: POST
```
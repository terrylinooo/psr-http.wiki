## Shieldon\Psr7\\[Request](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Request-Example)

Extends [Message](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Message-Example).

### withRequestTarget(`$requestTarget`)

Return an instance with the specific request-target.

- ***param*** `string` requestTarget `*`
- ***return*** `static`

Example:

```php
$request = $request->withRequestTarget('https://www.example2.com/en/');

echo $request->getRequestTarget();
// Outputs: https://www.example2.com/en/
```
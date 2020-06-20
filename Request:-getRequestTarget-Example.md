## Shieldon\Psr7\\[Request](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Request-Example)

Extends [Message](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Message-Example).

### getRequestTarget()

- ***return*** `string`

In most cases, this will be the origin-form of the composed URI, unless it is changed by `withRequestTarget` method.

Example:

```php
echo $request->getRequestTarget();
// Outputs: /
```
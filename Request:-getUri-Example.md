## Shieldon\Psr7\\[Request](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Request-Example)

Extends [Message](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Message-Example).

### getUri()

Retrieves the URI instance.

- ***return*** `UriInterface`

Example:

```php
echo $request->getUri()->getHost();
// Outputs: www.example.com
```

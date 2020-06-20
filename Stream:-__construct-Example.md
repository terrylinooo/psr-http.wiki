## Shieldon\Psr7\\[Stream](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Stream-Example)

### __construct

- **param** `resource` stream `*` *A valid resource.*

Example:

```php
$stream = new \Shieldon\Psr7\Stream(fopen('php://temp', 'r+'));
```

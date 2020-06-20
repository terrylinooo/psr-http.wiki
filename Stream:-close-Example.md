## Shieldon\Psr7\\[Stream](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Stream-Example)

### close()

loses the stream and any underlying resources.

- ***return*** `void`

Example:
```php
$stream = new Stream(fopen('php://temp', 'r+'));
/* ... do something ... */
$stream->close();
```

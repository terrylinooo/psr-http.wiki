## Shieldon\Psr7\\[Stream](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Stream-Example)

### __toString()

Reads all data from the stream into a string, from the beginning to end.

- ***return*** `string`

Example:

```php
$stream = new Stream(fopen('php://temp', 'r+'));
$stream->write('Foo Bar');

echo $stream;
// Outputs: Foo Bar
```

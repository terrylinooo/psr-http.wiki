## Shieldon\Psr7\\[Stream](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Stream-Example)

### write(`$string`)

- ***param*** `string` string `*` *The string that is to be written.*
- ***return*** `int` *Returns the number of bytes written to the stream.*

Example:

```php
$stream = new Stream(fopen('php://temp', 'r+'));
$stream->write('Foo Bar');

echo $stream->getContents();

// Outputs: Foo Bar
```
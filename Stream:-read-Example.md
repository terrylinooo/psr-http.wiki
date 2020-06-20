## Shieldon\Psr7\\[Stream](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Stream-Example)

### read(`$length`)

Read data from the stream.

- ***param*** `int` length `*` *Read up to $length bytes from the object and return them.*
- ***return*** `string`

Example:

```php
$stream = new Stream(fopen('php://temp', 'r+'));
$stream->write('Glory to Hong Kong');

echo $stream->read(5);

// Outputs: Glory
```
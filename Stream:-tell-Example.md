## Shieldon\Psr7\\[Stream](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Stream-Example)

### tell()

Returns the current position of the file read/write pointer

- ***return*** `int` Position of the file pointer

```php
$resource = fopen(BOOTSTRAP_DIR . '/sample/shieldon_logo.png', 'r+');
$stream = new Stream($resource);

$stream->seek(10);
echo $stream->tell();
// Outputs: 10

$stream->rewind();
echo $stream->tell();
// Outputs: 0

$stream->close();
```
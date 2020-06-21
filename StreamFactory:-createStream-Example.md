## Shieldon\Psr17\\[StreamFactory](https://github.com/terrylinooo/psr-http/wiki/PSR-17:-StreamFactory-Example)

### createStream(`$content`)

- ***param*** `string` content `= ""` *String content with which to populate the stream.*
- ***return*** `StreamInterface`

Example:

```php
$streamFactory = new StreamFactory();
$stream = $streamFactory->createStream('Foo Bar');

echo $stream;
// Outputs: Foo Bar
```
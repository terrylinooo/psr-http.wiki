## StreamFactory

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
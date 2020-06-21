## Shieldon\Psr17\\[StreamFactory](https://github.com/terrylinooo/psr-http/wiki/PSR-17:-StreamFactory-Example)

### createStreamFromResource(`$resource`)

Create a new stream from an existing resource.

- ***param*** `string` resource `*` *The PHP resource to use as the basis for the stream.*
- ***return*** `StreamInterface`

Example:

```php
$streamFactory = new StreamFactory();
$stream = $streamFactory->createStreamResource(
    fopen('php://temp', 'r+')
);
```
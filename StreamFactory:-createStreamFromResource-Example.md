## StreamFactory

### createStreamFromResource(`$resource`)

- ***param*** `string` resource `*` *The PHP resource to use as the basis for the stream.*
- ***return*** `StreamInterface`

Example:

```php
$streamFactory = new StreamFactory();
$stream = $streamFactory->createStreamResource(
    fopen('php://temp', 'r+')
);
```
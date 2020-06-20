## Shieldon\Psr7\\[Message](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Message-Example)

### withBody(`$body`)

Return an instance with the specified message body.

- ***param*** `StreamInterface` body `*` *Body.*
- ***return*** `static`

Example:

```php

$stream = new \Shieldon\Psr7\Stream(fopen('php://temp', 'r+'));
$stream->write('Foo Bar');

$message = $message->withBody($stream);

echo $message->getBody()->getContents();

// Outputs: Foo Bar
```
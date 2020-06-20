## Shieldon\Psr7\\[Message](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Message-Example)

### withProtocolVersion(`$version`)

Return an instance with the specified HTTP protocol version.

- ***param*** `string` version `*` *HTTP protocol version.*
- ***return*** `static`

Example:

```php
echo $message->getProtocolVersion();
// Outputs: 1.1

$message = $message->withProtocolVersion('2.0');

echo $message->getProtocolVersion();
// Outputs: 2.0
```
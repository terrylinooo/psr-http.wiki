## Shieldon\Psr7\\[Message](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Message-Example)

### getProtocolVersion()

Retrieves the HTTP protocol version as a string.

- ***return*** `string` *HTTP protocol version.*

Example:

```php
echo $message->getProtocolVersion();
// Outputs: 1.1
```
## Shieldon\Psr7\\[Message](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Message-Example)

### getBody()

Gets the body of the message.

- ***return*** `StreamInterface`

Example:

```php
$stream = $message->getBody();

// Assume the content is a HTML formatted string.
// getContent() is a method defined in StreamInterface.
echo $stream->getContents();

// Outputs: <html>...</html>
```
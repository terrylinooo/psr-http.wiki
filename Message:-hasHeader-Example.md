## Shieldon\Psr7\\[Message](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Message-Example)

### hasHeader(`$name`)

Checks if a header exists by the given case-insensitive name.

- ***param*** `string` name `*` *Case-insensitive header field name.*
- ***return*** `bool`

Example:

```php
if ($message->hasHeader('user-agent')) {
    echo 'Header user-agent exists.';
} else {
    echo 'Header user-agent does not exist.';
}
// Outputs: Header user-agent exists.
```
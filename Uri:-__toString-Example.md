## Shieldon\Psr7\\[Uri](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Uri-Example)

### __toString

Return the string representation as a URI reference.

- ***return*** `string`

Example:

```php
$uri = new Uri('http://example.com:8888/demo/#section-1');

echo $uri;
// Outputs: http://example.com:8888/demo/#section-1
```
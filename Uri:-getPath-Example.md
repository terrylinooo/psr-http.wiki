## Shieldon\Psr7\\[Uri](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Uri-Example)

### getPath

- ***return*** `string`

Example:

```php
$uri = new \Shieldon\Psr7\Uri(
    'https://example.com/post/?p=113&foo=bar#yes-i-do'
);

echo $uri->getPath();
// Outputs: /post/
```
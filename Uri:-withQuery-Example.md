## Shieldon\Psr7\\[Uri](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Uri-Example)

### withQuery(`$query`)

Return an instance with the specified query string.

- ***param*** `string` query `*` *The query string to use with the new instance.*
- ***return*** `static`

Example:

```php
echo $uri->getQuery();
// Outputs: p=113&foo=bar

$uri = $uri->witQuery('p=120&foo=baz');
echo $uri->getQuery();
// Outputs: p=120&foo=baz
```
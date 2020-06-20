## Shieldon\Psr7\\[Uri](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Uri-Example)

### withPath(`$path`)

Return an instance with the specified path.

- ***param*** `string` path `*` *The path to use with the new instance.*
- ***return*** `static`

Example:

```php
echo $uri->getPath();
// Outputs: /post/

$uri = $uri->withPath('/new-path');
echo $uri->getPath();
// Outputs: /new-path
```
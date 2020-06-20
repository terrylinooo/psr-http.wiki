## Shieldon\Psr7\\[Uri](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Uri-Example)

### withFragment(`$fragment`)

Return an instance with the specified URI fragment.

- ***param*** `string` fragment `*` *The fragment to use with the new instance.*
- ***return*** `static`

Example:

```php
echo $uri->getFragment();
// Outputs: yes-i-do

$uri = $uri->withFragment('no-i-cant');
echo $uri->getFragment();
// Outputs: no-i-cant
```
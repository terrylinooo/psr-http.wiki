## Shieldon\Psr7\\[Uri](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Uri-Example)

### getFragment

Retrieve the fragment component of the URI.

- ***return*** `string`

Example:

```php
$uri = new \Shieldon\Psr7\Uri(
    'https://example.com/post/?p=113&foo=bar#yes-i-do'
);

echo $uri->getFragment();
// Outputs: yes-i-do
```
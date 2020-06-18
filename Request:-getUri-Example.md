## [Request](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Request-Example)

Extends [Message](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Message-Example).

### getUri()

- ***return*** `UriInterface`

Example:

```php
echo $request->getUri()->getHost();
// Outputs: www.example.com
```

#### withUri(`$uri`, `$preserveHost`)

- ***param*** `UriInterface` uri `*` *New request URI to use.*
- ***param*** `string` preserveHost `*` *Preserve the original state of the Host header.*
- ***return*** `static`

Example:

```php
$request = new Request('GET', 'https://terryl.in/zh/', '', [], '1.1');

$newRequest = $request->withUri(new Uri('https://play.google.com'));
$newRequest2 = $newRequest->withUri(new Uri('https://www.facebook.com'), true);

echo $newRequest->getUri()->getHost();
// Outputs: play.google.com

echo $newRequest2->getUri()->getHost();
// Outputs: terryl.in
```
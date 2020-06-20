## PSR-7 HTTP Message Interfaces

Namespace

```php
Shieldon\Psr7\Request
```

### Request

- [__construct](https://github.com/terrylinooo/psr-http/wiki/Request:-__construct-Example)
- [getRequestTarget](https://github.com/terrylinooo/psr-http/wiki/Request:-getRequestTarget-Example)
- [withRequestTarget](https://github.com/terrylinooo/psr-http/wiki/Request:-withRequestTarget-Example)
- [getMethod](https://github.com/terrylinooo/psr-http/wiki/Request:-getMethod-Example)
- [withMethod](https://github.com/terrylinooo/psr-http/wiki/Request:-withMethod-Example)
- [getUri](https://github.com/terrylinooo/psr-http/wiki/Request:-getUri-Example)
- [withUri](https://github.com/terrylinooo/psr-http/wiki/Request:-withUri-Example)

#### __construct(`$method`, `$uri`, `$body`, `$headers`, `$version`)

- ***param*** `string` method `= "GET"` *Request HTTP method.*
- ***param*** `string|UriInterface` uri `= ""` *Request URI object URI or URL.*
- ***param*** `string|StreamInterface` body `= ""` *Request body - see setBody()*
- ***param*** `array` headers `= []` *Request headers.*
- ***param*** `string` version `= "1.1"` *Request protocol version.*

Example:

```php
$request = new \Shieldon\Psr7\Request('GET', 'https://www.example.com');
```

#### getRequestTarget()

- ***return*** `string`

In most cases, this will be the origin-form of the composed URI, unless it is changed by `withRequestTarget` method.

Example:

```php
echo $request->getRequestTarget();
// Outputs: /
```

#### withRequestTarget(`$requestTarget`)

- ***param*** `string` requestTarget `*`
- ***return*** `static`

Example:

```php
$request = $request->withRequestTarget('https://www.example2.com/en/');

echo $request->getRequestTarget();
// Outputs: https://www.example2.com/en/
```

#### getMethod()

- ***return*** `string`

Example:

```php
echo $request->getMethod();
// Outputs: GET
```

#### withMethod(`$method`)

- ***param*** `string` method `*` *Case-sensitive method.*
- ***return*** `static`

Example:

```php
$request = $request->withMethod('POST');
echo $request->getMethod();
// Outputs: POST
```

#### getUri()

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
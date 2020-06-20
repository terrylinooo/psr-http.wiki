## PSR-7 HTTP Message Interfaces

Namespace

```php
Shieldon\Psr7\Uri
```

### Uri

- [__construct](https://github.com/terrylinooo/psr-http/wiki/Uri:-__construct-Example) 
- [getScheme](https://github.com/terrylinooo/psr-http/wiki/Uri:-getScheme-Example) 
- [getAuthority](https://github.com/terrylinooo/psr-http/wiki/Uri:-getAuthority-Example) 
- [getUserInfo](https://github.com/terrylinooo/psr-http/wiki/Uri:-getUserInfo-Example) 
- [getHost](https://github.com/terrylinooo/psr-http/wiki/Uri:-getHost-Example) 
- [getPort](https://github.com/terrylinooo/psr-http/wiki/Uri:-getPort-Example) 
- [getPath](https://github.com/terrylinooo/psr-http/wiki/Uri:-getPath-Example) 
- [getQuery](https://github.com/terrylinooo/psr-http/wiki/Uri:-getQuery-Example) 
- [getFragment](https://github.com/terrylinooo/psr-http/wiki/Uri:-getFragment-Example) 
- [withScheme](https://github.com/terrylinooo/psr-http/wiki/Uri:-withScheme-Example) 
- [withUserInfo](https://github.com/terrylinooo/psr-http/wiki/Uri:-withUserInfo-Example) 
- [withHost](https://github.com/terrylinooo/psr-http/wiki/Uri:-withHost-Example) 
- [withPort](https://github.com/terrylinooo/psr-http/wiki/Uri:-withPort-Example) 
- [withPath](https://github.com/terrylinooo/psr-http/wiki/Uri:-withPath-Example) 
- [withQuery](https://github.com/terrylinooo/psr-http/wiki/Uri:-withQuery-Example) 
- [withFragment](https://github.com/terrylinooo/psr-http/wiki/Uri:-withFragment-Example) 
- [__toString](https://github.com/terrylinooo/psr-http/wiki/Uri:-__toString-Example) 

#### __construct

- ***param*** `string` uri `= ""` *The URI.*

Example:
```php
$uri = new \Shieldon\Psr7\Uri('https://www.example.com');
```

#### getScheme()

- ***return*** `string`

Example:

```php
$uri = new \Shieldon\Psr7\Uri(
    'https://www.example.com'
);
echo $uri->getScheme();
// Outputs: https
```

#### getAuthority()

- ***return*** `string`

Example:

```php
$uri = new \Shieldon\Psr7\Uri(
    'https://terry:1234@example.com:8888/phpMyAdmin/'
);
echo $uri->getAuthority();
// Outputs: terry:1234@example.com:8888
```

#### getUserInfo()

- ***return*** `string`

Example:

```php
$uri = new \Shieldon\Psr7\Uri(
    'https://terry:1234@example.com:8888/phpMyAdmin/'
);
echo $uri->getUserInfo();
// Outputs: terry:1234
```

#### getHost()

- ***return*** `string`

Example:

```php
$uri = new \Shieldon\Psr7\Uri(
    'https://terry:1234@example.com:8888/phpMyAdmin/'
);
echo $uri->getHost();
// Outputs: example.com
```

#### getPort()

- ***return*** `int|null`

Example:

```php
$uri = new \Shieldon\Psr7\Uri(
    'https://terry:1234@example.com:8888/phpMyAdmin/'
);
echo $uri->getPort();
// Outputs: 8888
```

#### getPath

- ***return*** `string`

Example:

```php
$uri = new \Shieldon\Psr7\Uri(
    'https://example.com/post/?p=113&foo=bar#yes-i-do'
);
echo $uri->getPath();
// Outputs: /post/
```

#### getQuery

- ***return*** `string`

Example:

```php
$uri = new \Shieldon\Psr7\Uri(
    'https://example.com/post/?p=113&foo=bar#yes-i-do'
);
echo $uri->getQuery();
// Outputs: p=113&foo=bar
```

#### getFragment

- ***return*** `string`

Example:

```php
$uri = new \Shieldon\Psr7\Uri(
    'https://example.com/post/?p=113&foo=bar#yes-i-do'
);
echo $uri->getFragment();
// Outputs: yes-i-do
```

#### withScheme(`$scheme`)

- ***param*** `string` scheme `*` *The scheme to use with the new instance.*
- ***return*** `static`

Example:

```php
echo $uri->getScheme();
// Outputs: https

$url = $uri->withScheme('http');
echo $uri->getScheme();
// Outputs: http
```

#### withUserInfo(`$user`, `$password`)

- ***param*** `string` user `*` *The user name to use for authority.*
- ***param*** `string|null` password `= null` *The password associated with $user.*

- ***return*** `static`

Example:

```php
echo $uri->getUserInfo();
// Outputs: terry:1234

$url = $uri->withUserInfo('jack', '5678');
echo $uri->getUserInfo();
// Outputs: jack:5678
```

#### withHost(`$host`)

- ***param*** `string` host `*` *The hostname to use with the new instance.*
- ***return*** `static`

Example:

```php
echo $uri->getHost();
// Outputs: example.com

$url = $uri->withHost('terryl.in');
echo $uri->getHost();
// Outputs: terryl.in
```

#### withPort(`$port`)

- ***param*** `int|null` port `*` *The port to use with the new instance; a null value removes the port information.*
- ***return*** `static`

Example:

```php
echo $uri->getPort();
// Outputs: 8888

$uri = $uri->withPort(443);
echo $uri->getPort();
// Outputs: 443

$uri = $uri->withPort(null);
echo $uri->getPort();
// Outputs:
```

#### withPath(`$path`)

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

#### withQuery(`$query`)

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

#### withFragment(`$fragment`)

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

#### __toString

- ***return*** `string`

Example:

```php
$uri = new Uri('http://example.com:8888/demo/#section-1');
echo $uri;
// Outputs: http://example.com:8888/demo/#section-1
```

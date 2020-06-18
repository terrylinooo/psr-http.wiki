## PSR 17 Factories

### ServerRequestFactory

- [createServerRequest](https://github.com/terrylinooo/psr-http/wiki/ServerRequestFactory:-createServerRequest-Example)
- [::fromGlobal](https://github.com/terrylinooo/psr-http/wiki/ServerRequestFactory:-fromGlobal-Example) `(Non-PSR)`

#### __construct

None

Example:

```php
use Shieldon\Psr17\ServerRequestFactory;

$serverRequestFactory = new ServerRequestFactory();
```

#### createServerRequest(`$method`, `$uri`, `$serverParams`)

- ***param*** `string` method `*`*The HTTP method associated with the request.*
- ***param*** `UriInterface|string` uri `*`*The URI associated with the request.*
- ***param*** `array` serverParams `= []` *An array of Server API (SAPI) parameters with which to seed the generated request instance.*
- ***return*** `ServerRequestInterface`

Examples:

```php
$serverRequestFactory = new ServerRequestFactory();

$method = 'GET';
$url = 'https://www.yourwebsite.com/current-page/';

$serverRequest = $serverRequestFactory->createServerRequest($method, $uri);
```

#### ::fromGlobal()

 `(Non-PSR)`

- ***return*** `ServerRequestInterface`

Examples:

```php
$serverRequest = ServerRequestFactory::fromGlobal();
```
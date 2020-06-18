### RequestFactory

- createRequest

#### __construct

None

#### createRequest(`$method`, `$uri`)

- ***param*** `string ` method `*` *The HTTP method associated with the request.*
- ***param*** `UriInterface|string` uri `*` *The URI associated with the request.*
- ***return*** `RequestInterface`

Example:

```php
use Shieldon\Psr17\RequestFactory;

$requestFactory = new RequestFactory();
$request = $requestFactory->createRequest('GET', 'https://www.google.com');
```

### ServerRequestFactory

- createServerRequest
- ::fromGlobal `(Non-PSR)`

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
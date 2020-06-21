## PSR 17 Factories

Namespace

```php
Shieldon\Psr17\RequestFactory
```

### RequestFactory

- [createRequest](https://github.com/terrylinooo/psr-http/wiki/RequestFactory:-createRequest-Example)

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
## PSR 17 Factories

Namespace

```php
Shieldon\Psr17\ResponseFactory
```

### ResponseFactory

- [createResponse](https://github.com/terrylinooo/psr-http/wiki/ResponseFactory:-createResponse-Example)

#### __construct

None

#### createResponse(`$code`, `$reasonPhrase`)

- ***param*** `int` code `= 200` *The HTTP status code.*
- ***param*** `string` reasonPhrase `= ''` *The reason phrase to associate with the status code.*
- ***return*** `ResponseInterface`

Example:
```php
use Shieldon\Psr17\ResponseFactory;

$responseFactory = new ResponseFactory();
$response = $responseFactory->createResponse(200, 'OK');
```
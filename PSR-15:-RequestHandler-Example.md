## HTTP Server Request Handlers

Namespace

```php
Shieldon\Psr15\RequestHandler
```

### RequestHandler

- [__construct](https://github.com/terrylinooo/psr-http/wiki/RequestHandler:-__construct-Example)
- [add](https://github.com/terrylinooo/psr-http/wiki/RequestHandler:-add-Example)
- [handle](https://github.com/terrylinooo/psr-http/wiki/RequestHandler:-handle-Example)

#### __construct(`$fallbackHandler`)

- ***param*** `RequestHandlerInterface` fallbackHandler `*` *The request handler.*

Example:

```php
$finalHandler = new FinalHandler();

$app = new RequestHandler($finalHandler);
$app->add(new ApiMiddleware());
$app->add(new StringMiddleware());

$response = $app->handle(ServerRequestFactory::fromGlobal());
```

#### add(`$middleware`)

- ***param*** `MiddlewareInterface` middleware `*` *The middleware.*
- ***return*** `void`

Example:

```php
$app->add(new ApiMiddleware());
```

#### handle(`request`)

- ***param*** `ServerRequestInterface` request `*` *The server request.*
- ***return*** `ResponseInterface`

Example:

```php
$response = $app->handle(ServerRequestFactory::fromGlobal());
```
## HTTP Server Request Handlers

### RequestHandler

- add
- handle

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
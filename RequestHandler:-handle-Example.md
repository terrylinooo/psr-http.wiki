## Shieldon\Psr15\\[RequestHandler](https://github.com/terrylinooo/psr-http/wiki/PSR-15:-RequestHandler-Example)

### handle(`request`)

- ***param*** `ServerRequestInterface` request `*` *The server request.*
- ***return*** `ResponseInterface`

Example:

```php
$finalHandler = new FinalHandler();

$app = new RequestHandler($finalHandler);
$app->add(new ApiMiddleware());
$app->add(new StringMiddleware());

$response = $app->handle(ServerRequestFactory::fromGlobal());
```
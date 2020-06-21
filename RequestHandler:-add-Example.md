## Shieldon\Psr15\\[RequestHandler](https://github.com/terrylinooo/psr-http/wiki/PSR-15:-RequestHandler-Example)

### add(`$middleware`)

- ***param*** `MiddlewareInterface` middleware `*` *The middleware.*
- ***return*** `void`

Example:

```php
$finalHandler = new FinalHandler();

$app = new RequestHandler($finalHandler);
$app->add(new ApiMiddleware());
$app->add(new StringMiddleware());

$response = $app->handle(ServerRequestFactory::fromGlobal());
```
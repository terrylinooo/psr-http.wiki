## Shieldon\Psr15\\[RequestHandler](https://github.com/terrylinooo/psr-http/wiki/PSR-15:-RequestHandler-Example)

### __construct(`$fallbackHandler`)

- ***param*** `RequestHandlerInterface` fallbackHandler `*` *The request handler.*

Example:

```php
$finalHandler = new FinalHandler();

$app = new RequestHandler($finalHandler);
$app->add(new ApiMiddleware());
$app->add(new StringMiddleware());

$response = $app->handle(ServerRequestFactory::fromGlobal());
```
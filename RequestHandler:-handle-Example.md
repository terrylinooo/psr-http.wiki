## [RequestHandler](https://github.com/terrylinooo/psr-http/wiki/PSR-15:-RequestHandler-Example)

### handle(`request`)

- ***param*** `ServerRequestInterface` request `*` *The server request.*
- ***return*** `ResponseInterface`

Example:

```php
$response = $app->handle(ServerRequestFactory::fromGlobal());
```
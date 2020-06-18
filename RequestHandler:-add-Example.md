## [RequestHandler](https://github.com/terrylinooo/psr-http/wiki/PSR-15:-RequestHandler-Example)

### add(`$middleware`)

- ***param*** `MiddlewareInterface` middleware `*` *The middleware.*
- ***return*** `void`

Example:

```php
$app->add(new ApiMiddleware());
```
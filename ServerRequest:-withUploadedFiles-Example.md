## Shieldon\Psr7\\[ServerRequest](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-ServerRequest-Example)

Extends [Request](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Request-Example).

### withUploadedFiles(`$uploadedFiles`)

Create a new instance with the specified uploaded files.

- ***param*** `array` uploadedFiles `*` *An array tree of UploadedFileInterface instances.*
- ***return*** `static`

Example:

```php
$serverRequest = ServerRequestFactory::fromGlobal();
$serverRequest = $serverRequest->withUploadedFiles($newUploadedFiles);
```
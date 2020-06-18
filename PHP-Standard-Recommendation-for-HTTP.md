# PHP Standard Recommendation for HTTP

## Install

```php
composer require shieldon/psr-http
```

Requires at least PHP 7.1 to run.

## Run test
```bash
composer install
composer test
```

## Table of Contents

- **PSR-17**: *HTTP Factories*
    - [RequestFactory](https://github.com/terrylinooo/psr-http#requestfactory)
    - [ServerRequestFactory](https://github.com/terrylinooo/psr-http#serverrequestfactory)
    - [ResponseFactory](https://github.com/terrylinooo/psr-http#responsefactory)
    - [StreamFactory](https://github.com/terrylinooo/psr-http#streamfactory)
    - [UploadedFileFactory](https://github.com/terrylinooo/psr-http#uploadedfilefactory)
    - [UriFactory](https://github.com/terrylinooo/psr-http#urifactory)
- **PSR-7**: *HTTP Message Interfaces*
    - [Message](https://github.com/terrylinooo/psr-http#message)
    - [Request](https://github.com/terrylinooo/psr-http#request) *(externds Message)*
    - [ServerRequest](https://github.com/terrylinooo/psr-http#serverrequest) *(externds Request)*
    - [Response](https://github.com/terrylinooo/psr-http#response)
    - [Stream](https://github.com/terrylinooo/psr-http#stream)
    - [UploadedFile](https://github.com/terrylinooo/psr-http#uploadedfile)
    - [Uri](https://github.com/terrylinooo/psr-http#uri)
- **PSR-15**: *HTTP Server Request Handlers*
    - [RequestHandler](https://github.com/terrylinooo/psr-http#requesthandler)
    - [Middleware](https://github.com/terrylinooo/psr-http#middleware)


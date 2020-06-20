## Shieldon\Psr7\Message\\[Response](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Response-Example)

Extends [Message](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Message-Example).

### __construct

- ***param*** `int` status `= 200` *Response HTTP status code.*
- ***param*** `array` headers `= []` *Response headers.*
- ***param*** `StreamInterface|string` body `= ""` *Response body.*
- ***param*** `string` version `= "1.1"` *Response protocol version.*
- ***param*** `string` reason `= "OK"` *Reasponse HTTP reason phrase.*

Example:
```php
$response = new \Shieldon\Psr7\Response();
```
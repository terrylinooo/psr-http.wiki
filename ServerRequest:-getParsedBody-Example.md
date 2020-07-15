## Shieldon\Psr7\\[ServerRequest](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-ServerRequest-Example)

Extends [Request](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Request-Example).

### getParsedBody()

Retrieve any parameters provided in the request body.

- ***return*** `null|array|object`

Example:

```php
// Typically, $parsedBody is equal to $_POST superglobal.
$parsedBody = $serverRequest->getParsedBody();
```


### The Behavior of Handling Request Body

Shieldon PSR-HTTP is ready for RESTful, the following content explains how PRS-HTTP deals with the request body.

The `getParsedBody` method will return:

- **(A)** An array of the superglobal *$_POST* if the request request method is `POST` and the Content-Type is one of the following types:
    - `multipart/form-data`
    - `application/x-www-form-urlencode`
    

- **(B)** A JSON object if the request fit to the following conditions.
    - The request Content-Type is `application/json`
    - The request body is a valid *JSON-formatted* string.
    - The request method is not `GET`.

- **(C)** An array parsed from HTTP build query:
    - The condition is neither A or B.
    - The request method is not `GET`.

- **(D)** `null` if the condition is none of above.

#### Summary

| Condition| Method | Content-type | Parsed-body |
| --- | --- | --- | --- |
| A | POST | multipart/form-data<br />application/x-www-form-urlencode | array |
| B | ALL excepts GET | application/json | object  |
| C | ALL excepts GET | All excepts A or B | array |
| D | - | - | null |

Hope this helps.
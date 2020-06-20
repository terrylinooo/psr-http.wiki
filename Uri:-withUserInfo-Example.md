## Shieldon\Psr7\\[Uri](https://github.com/terrylinooo/psr-http/wiki/PSR-7:-Uri-Example)

### withUserInfo(`$user`, `$password`)

Return an instance with the specified user information.

- ***param*** `string` user `*` *The user name to use for authority.*
- ***param*** `string|null` password `= null` *The password associated with $user.*
- ***return*** `static`

Example:

```php
echo $uri->getUserInfo();
// Outputs: terry:1234

$url = $uri->withUserInfo('jack', '5678');

echo $uri->getUserInfo();
// Outputs: jack:5678
```
## PSR 17 Factories

Namespace

```php
Shieldon\Psr17\UploadedFileFactory
```

### UploadedFileFactory

- [createUploadedFile](https://github.com/terrylinooo/psr-http/wiki/UploadedFileFactory:-createUploadedFile-Example)

#### __construct

None

#### createUploadedFile(`$stream`, `$size`, `$error`, `$clientFilename`, `$clientMediaType`)

- ***param*** `StreamInterface` stream `*` *The underlying stream representing the uploaded file content.*
- ***param*** `int|null` size `= null` *The size of the file in bytes.*
- ***param*** `int` error `= 0` *The PHP file upload error.*
- ***param*** `string|null` clientFilename `= null` *The filename as provided by the client, if any.*
- ***param*** `string|null` clientMediaType `= null` *The media type as provided by the client, if any.*
- ***return*** `UploadedFileInterface`

Example:

```php
$uploadedFileFactory = new UploadedFileFactory();

$sourcePath = BOOTSTRAP_DIR . '/sample/shieldon_logo.png';
$targetPath = STORAGE_DIR . '/images/shieldon_logo.png';

$streamFactory = new StreamFactory();
$uploadedFileFactory = new UploadedFileFactory();

$stream = $streamFactory->createStreamFromFile($sourcePath);
$uploadedFile = $uploadedFileFactory->createUploadedFile($stream);

// Move file from $sourcePath to $targetPath.
$uploadedFile->moveTo($targetPath);
```
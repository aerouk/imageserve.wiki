# Configuration

The configuration file is held within the `app/config/` directory, where multiple values can be altered to manipulate how images are saved, displayed and served to users.

## Options

#### RAW_IMAGE
This value controls whether just the raw image file should be served or a HTML page containing the image. The HTML page can be altered to contain anything you'd like, including Twitter card meta tags (already included!) If set to `true`, just the image will be displayed.
```php
define('RAW_IMAGE', true);
```

#### PASSKEY
Setting this value controls the passkey you'll need to provide to upload images to the application. More information on what this is used for at [**/wiki/Setup**](https://github.com/aerouk/imageserve/wiki/Setup).
```php
define('PASSKEY', "password goes here");
```

#### APP_NAME
This value will set the prefix of the `<title>` element on HTML-view pages.
```php
define('APP_NAME', "application name");
```
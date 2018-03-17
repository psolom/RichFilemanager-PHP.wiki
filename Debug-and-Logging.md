If you have any problem using RichFilemanager you may want to see what's happening.

All logs are stored at your local filesystem, so you have to configure your [Local filesystem storage](#local-filesystem-storage)

To enable logger set `logger`.`enabled` option to _true_, also you can specify full path to logfile with `logger`.`file` option:

```php
$config = [
    'logger' => [
        'enabled' => true,
        'file' => '/var/log/filemanager.log',
    ],
];

$local = new \RFM\Repository\Local\Storage($config);
```

Notice that, by default, logs are disabled and logfile location is defined by `sys_get_temp_dir()` PHP function:
- Linux: _/tmp/filemanager.log_
- Windows 7: _C:\Users\\%username%\AppData\Local\Temp\filemanager.log_
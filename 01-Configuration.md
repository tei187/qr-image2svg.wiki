```php
tei187\QrImage2Svg\Configuration::class
```

# Description

Represents the configuration settings for the QR code conversion process.

This class provides methods to set and retrieve the various configuration parameters,
such as the number of steps, threshold value, color channel, input path, output directory,
and file name. It also includes validation logic to ensure the configuration parameters
are within the expected ranges.


# Usage

## Constructor parameters

| Parameter                | Type         | | Default | Description |
|--------------------------|:------------:|-|:-:|:--|
| ***inputDir***           | null, string | | `null` | The directory in which input images are stored. |
| ***outputDir***          | null, string | | `null` | The directory to which output images should be saved. |
| ***fileName***           | null, string | | `null` | File name of the input file (within input directory). |
| ***steps***              | null, int    | | `null` | Number of modules per axis in QR code (if known). At least 21, at most 177. |
| ***threshold***          | int          | | `DEFAULT_THRESHOLD` | Threshold value used to differentiate between background and code fill. At least 0, at most 255. |
| ***channel***            | string       | | `DEFAULT_CHANNEL` | Channel which will be used in analysis. |
| ***imUseMagickPrefix***  | bool         | | `true` | ImageMagick-CLI-specific. Whether commands should use 'magick' prefix. |
| ***imUseConvertPrefix*** | bool         | | `true` | ImageMagick-CLI-specific. Whether convert commands should use 'convert' prefix. |

```php
use tei187\QrImage2Svg\Configuration;

$config = new Configuration(
    '/input',     // input directory, where files are ready to process
    '/output',    // output directory, where files will be saved
    'image.jpg',  // name of the input file
    null,         // steps (setting null will launch process attempting to find the number)
    200,          // threshold
    'red',        // color channel
    true,         // use 'magick' prefix in CLI commands
    false,         // dont use 'convert' prefix in CLI commands
);
```


## Path handling

### Setting directories paths

See PathValidator for directory-specific methods and settings.

Configuration class handles two types of paths: input and output.

Input directory path is considered to be the directory which holds the QR codes images to process. Output directory path is considered to be the directory to which outcome SVG files are saved. Both of these are required to be manually set up by user.

Paths are validated through `PathValidator` class. In order to set these paths, use `setInputDir()` and `setOutputDir()`, where arguments are paths to directories. It is best to set up absolute paths, as using relative paths requires further configuration in `PathValidator` static class.

```php
$config->setInputDir('/upload');
$config->setOutputDir('/download');
```
To get these paths, you can use `getInputDir()` and `getOutputDir()`.


### File handling

See PathValidator for file-specific methods and settings.

Input file has to be contained within previously set input directory path. It has to be a valid image file. @see for supported file types.

In order to set the filename, use `setFileName()` where argument is the full filename.

```php
$config->setFileName('image.jpg');
```

This will assign the argument to `$fileName` property, as well as fill `$fileExtension` and `$fileBase`.


### Full paths
To retrieve the full input path of the file, use `getFullInputPath()`. It accepts a boolean argument `validate`, which flags whether or not the path should be validated before being returned (turned off by default).
```php
$config->getFullInputPath(); // returns '/upload/image.jpg`
```

To retrieve full output path of the file, use `getFullOutputPath()`, which accepts two arguments: ?string `suffix` (`null` by default) and boolean `validate` (`false` by default). First one, if filled, will add a underscored suffix to the file's name before extension. The other as above.
```php
$config->getFullOutputPath('test'); // returns '/output/image_test.jpg'
```
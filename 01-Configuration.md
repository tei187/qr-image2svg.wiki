```php
tei187\QrImage2Svg\Configuration::class
```

<br>

# **Description**

Represents the configuration settings for the QR code conversion process.

This class provides methods to set and retrieve the various configuration parameters,
such as the number of steps, threshold value, color channel, input path, output directory,
and file name. It also includes validation logic to ensure the configuration parameters
are within the expected ranges.

<br>

# **Usage**

## **Constructor parameters**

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
    false,        // dont use 'convert' prefix in CLI commands
);
```

<br>

## **Path handling**

### **Setting directories paths**

See PathValidator for directory-specific methods and settings.

Configuration class handles two types of paths: input and output.

Input directory path is considered to be the directory which holds the QR codes images to process. Output directory path is considered to be the directory to which outcome SVG files are saved. Both of these are required to be manually set up by user.

Paths are validated through `PathValidator` class. In order to set these paths, use `setInputDir()` and `setOutputDir()`, where arguments are paths to directories. It is best to set up absolute paths, as using relative paths requires further configuration in `PathValidator` static class.

```php
$config->setInputDir('/upload');
$config->setOutputDir('/download');
```
To get these paths, you can use `getInputDir()` and `getOutputDir()`.

<br>

### **File handling**

See PathValidator for file-specific methods and settings.

Input file has to be contained within previously set input directory path. It has to be a valid image file. @see for supported file types.

In order to set the filename, use `setFileName()` where argument is the full filename.

```php
$config->setFileName('image.jpg');
```

This will assign the argument to `$fileName` property, as well as fill `$fileExtension` and `$fileBase`, accessible through `getFileName()`, `getFileExtension()` and `getFileBase()` respectively.

<br>

### **Full paths**
To retrieve the full input path of the file, use `getFullInputPath()`. It accepts a boolean argument `validate`, which flags whether or not the path should be validated before being returned (turned off by default).
```php
$config->getFullInputPath(); // returns '/upload/image.jpg`
```

To retrieve full output path of the file, use `getFullOutputPath()`, which accepts two arguments: ?string `suffix` (`null` by default) and boolean `validate` (`false` by default). First one, if filled, will add a underscored suffix to the file's name before extension. The other as above.
```php
$config->getFullOutputPath('test'); // returns '/output/image_test.jpg'
```

<br>

## **Other setters and getters**

<br>

### **Steps / modules**

Steps describe the amount of modules per-axis in QR code.

When setting these manually, you need to know the correct value. Otherwise, the process will be interrupted or result with corrupted SVG. It must be a integer value between 21 and 177 (min and max amount of modules for QR codes).
```php
$this->setSteps(30);
```

If you are not sure about the value, you can set it to `null`. This will cause a processor-based method to run and try to find the value by analysing the image.
```php
$this->setSteps(null);
```

To retrieve the current value, use `getSteps()` method.

<br>

### **Threshold**

Threshold is used in image analysis and partially in module matrix creation. It signifies the "cut-off" value, differentiating between filled and unfilled tiles. It will always be an integer value between `0` and `255`. By default it takes the value of `DEFAULT_THRESHOLD` constant being `127`.

```php
$this->setThreshold(200);
```

To retrieve the current value, use `getThreshold()` method.

|NOTICE!|
|---|
|Threshold handling by image processors is only partially implemented at the time.|

<br>

### **Channels**

Color channel selection is intertwined with threshold. It defines a specific color channel to use in analysis. It has to be a string value of `"red"`, `"green"` or `"blue"`. By default it takes the value of `DEFAULT_CHANNEL` constant being `"red"`.

```php
$this->setChannel("red");
```

To retrieve the current value, use `getChannel()` method.

<br>

### **ImageMagick CLI specific methods**

There are several IM-CLI-specific methods which determine how the commands should be formed. Setters take in boolean argument, getters return boolean value.

```php
$this->setImMagickPrefixUse(true);
$this->setImConvertPrefixUse(true);
// magick convert ...

$this->setImMagickPrefixUse(true);
$this->setImConvertPrefixUse(false);
// magick ...

$this->setImMagickPrefixUse(false);
$this->setImConvertPrefixUse(true);
// convert ...
```

Setting both of these to `false` is possible but would likely not work. Leaving it in as a weird option to talk about.

To retrieve the current states, use `getImMagickPrefixUse()` and `getImConvertPrefixUse()` methods.
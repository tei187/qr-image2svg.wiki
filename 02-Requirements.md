This package uses up to three image processing routines, which require different solutions to work. You will need one of the following installed in order to work with the package.

<br>

## **GD library**
GD is a graphics library for dynamically manipulating images. To use GD in PHP, you will need to make sure that the GD extension is enabled in your PHP installation. You can check if GD is enabled by running the following command in your terminal:

* Linux
    ```
    php -m | grep gd
    ```
* Windows
    ```
    php -m | findstr gd
    ```

If GD is not enabled, you can enable it by installing the GD library and enabling the GD extension in your php.ini file.

<br>

## **Imagick PHP Extension**
Imagick is a PHP extension that allows you to create, edit, and convert images using the ImageMagick library. To use Imagick in PHP, you will need to install the Imagick PHP extension as it is often not within default packages. You can check if Imagick is enabled by running the following command in your terminal:

* Linux
  ```
  php -m | grep imagick
  ```
* Windows
  ```
  php -m | findstr imagick
  ```

To install Imagick PHP extension, see [Michele Locati Github page](https://mlocati.github.io/articles/php-windows-imagick.html) for Windows installation or [PECL installation](https://www.php.net/manual/en/install.pecl.php) with [Imagick Installation](https://www.php.net/manual/en/imagick.installation.php).

<br>

## **ImageMagick CLI**
ImageMagick is a command-line tool for manipulating images. To use ImageMagick CLI in your package, you will need to install the ImageMagick library on your system. To check whether ImageMagick is already installed on your system, try:

```shell
magick -version
```

If you don't have ImageMagick CLI installed, see [ImageMagick download section](https://imagemagick.org/script/download.php) to get the software.

After installing ImageMagick, you can use the `convert` or `magick` commands (depending on installation) to manipulate images from the command line.
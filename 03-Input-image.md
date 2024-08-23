## **Intro**
This package in its current form has a rather limited scope when it comes to handling the input images. That being said, it requires the images to be prepared in a specific fashion in order to maximize efficiency and correctness of outcome.

<br>

---

<br>

## **Image type support**
This package supports images of following MIME types:
- `image/bmp`,
- `image/gif`,
- `image/jpeg`,
- `image/jp2`,
- `image/png`,
- `image/webp`.

These are supported by GD library by default, but with Imagick or ImageMagick CLI implementations it may differ based on the version or package used. To check your supported file types with these, use this:

```cmd
magick identify -list format
```

<br>

## **Image size**
There is no defined limit nor minimal image size for this package to work properly. Essentially, the module size could be 1x1 pixel in dimensions. However, for efficiency of automatically defining the modules, smaller images will be enlarged to more easily manageable dimensions, in a manner that one module is at least 10x10 pixels. It is done so to ease finding the middle point of each module and checking if it's filled or blank, as well as behaves as a workaround of antialiased or blury images.

<br>

## **Image specificity**

* Input QR should be of square form.
* It should not be malformed or in any way skewed or transformed.
* It can be somewhat blurry or antialiased but rather to a reasonable amount, as there is no sharpening filtering applied to the images.
* It does not have to black and white, but in this case it would require manual configuration.
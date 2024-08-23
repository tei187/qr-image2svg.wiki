## **About**

This package was designed specifically to get an exact representation of QR codes initially in image bitmap form to a SVG vector form. It is advantegous to use it for prepress solutions, when QR code print quality is of importance.

<br>

## **Story time**

One of the companies I work with operates in printing industry. Their approach towards handling artwork files is set to maximize the product quality, even if it includes adjusting the artwork itself. This is quite important with barcodes, when poor print quality may turn it to be corrupted or not possible to properly scan. As long as 1D barcodes can be simply regenerated without much issue, 2D codes can be quite tricky due to their increased variability.

Sadly, common contour tracing created outcomes that did not quite make the cut - codes were not even, nor straight and often not quite as matching as they should. Regeneration of 2D codes was out of the question, because we would have to set up the generator with same exact settings, and even then in some edge cases we were producing a slightly different code, even though it read the same.

A different solution was needed and largely because we couldn't find anything at least remotely relevant, this package came to existence.
# Documentation

## `#ifndef IMPROC_H #define IMPROC_H`

 * **Author:** Arnold Meijster (a.meijster@rug.nl), Niels Bugel (n.a.bugel@rug.nl)
 * **Version:** 3.0
 * **Copyright:** Copyright (c) 2022

     <p>

## `IntImage allocateIntImage(int width, int height, int minValue, int maxValue)`

 * **Parameters:**
   * `width` — The width of the image in pixels.
   * `height` — The height of the image in pixels.
   * `minValue` — The minimum possible value this image should be able to contain.
   * `maxValue` — The maximum possible value this image should be able to contain.
 * **Returns:** IntImage A newly allocated IntImage. Note that you should free the resulting image when you are done with it.

## `IntImage allocateDefaultIntImage(int width, int height)`

 * **Parameters:**
   * `width` — The width of the image in pixels.
   * `height` — The height of the image in pixels.
 * **Returns:** IntImage A newly allocated IntImage. Note that you should free the resulting image when you are done with it.

## `IntImage allocateFromIntImage(IntImage image)`

 * **Parameters:** `image` — The image whose properties to copy.
 * **Returns:** IntImage A newly allocated IntImage.

## `IntImage copyIntImage(IntImage image)`

 * **Parameters:** `image` — The image to copy
 * **Returns:** IntImage A copy of the provided image

## `IntImage allocateIntImageGrid(int minX, int maxX, int minY, int maxY, int minValue, int maxValue)`

 * **Parameters:**
   * `minX` — The start of the image domain in the x direction.
   * `maxX` — The end of the image domain in the x direction.
   * `minY` — The start of the image domain in the y direction.
   * `maxY` — The end of the image domain in the y direction.
   * `minValue` — The minimum possible value this image should be able to contain.
   * `maxValue` — The maximum possible value this image should be able to contain.
 * **Returns:** IntImage A newly allocated IntImage. Note that you should free the resulting image when you are done with it.

## `IntImage allocateIntImageGridDomain(ImageDomain domain, int minValue, int maxValue)`

 * **Parameters:**
   * `domain` — Domain the image should have
   * `minValue` — The minimum possible value this image should be able to contain.
   * `maxValue` — The maximum possible value this image should be able to contain.
 * **Returns:** IntImage A newly allocated IntImage. Note that you should free the resulting image when you are done with it.

## `void freeIntImage(IntImage image)`

 * **Parameters:** `image` — The image for which to free the memory.

## `ImageDomain getIntImageDomain(IntImage image)`

 * **Parameters:** `image` — The image from which to retrieve the domain.
 * **Returns:** ImageDomain The domain of the image.

## `void getImageDomainValues(ImageDomain domain, int *minX, int *maxX, int *minY, int *maxY)`

 * **Parameters:**
   * `domain` — The domain of the image
   * `minX` — The start of the image domain in the x direction.
   * `maxX` — The end of the image domain in the x direction.
   * `minY` — The start of the image domain in the y direction.
   * `maxY` — The end of the image domain in the y direction.

## `void getMinMax(IntImage image, int *minimalValue, int *maximalValue)`

 * **Parameters:**
   * `image` — The image in which to find the minimum and maximum values.
   * `minimalValue` — The resulting minimal value will be put here.
   * `maximalValue` — The resulting maximal value will be put here.

## `void getDynamicRange(IntImage image, int *minRange, int *maxRange)`

 * **Parameters:**
   * `image` — The image from which to retrieve the dynamic range.
   * `minRange` — The minimum possible value this image is able to contain will be put here.
   * `maxRange` — The maximum possible value this image is able to contain will be put here.

## `int getIntPixel(IntImage image, int x, int y)`

 * **Parameters:**
   * `image` — The image from which to retrieve the pixel value.
   * `x` — The x coordinate of the pixel to retrieve.
   * `y` — The y coordinate of the pixel to retrieve.
 * **Returns:** int The grey value at (x,y).

## `int getIntPixelI(IntImage image, int x, int y)`

 * **Parameters:**
   * `image` — The image from which to retrieve the pixel value.
   * `x` — The x coordinate of the pixel to retrieve.
   * `y` — The y coordinate of the pixel to retrieve.
 * **Returns:** int The grey value at (x,y).

## `void setIntPixel(IntImage *image, int x, int y, int greyValue)`

 * **Parameters:**
   * `image` — The image in which to set the pixel value.
   * `x` — The x coordinate of the pixel to set.
   * `y` — The y coordinate of the pixel to set.
   * `greyValue` — The grey value to put at (x,y).

## `void setIntPixelI(IntImage *image, int x, int y, int greyValue)`

 * **Parameters:**
   * `image` — The image in which to set the pixel value.
   * `x` — The x coordinate of the pixel to set.
   * `y` — The y coordinate of the pixel to set.
   * `greyValue` — The grey value to put at (x,y).

## `void setAllIntPixels(IntImage *image, int greyValue)`

 * **Parameters:**
   * `image` — The image in which to set all the pixel values.
   * `greyValue` — The grey value to put in the image.

## `void setDynamicRange(IntImage *image, int newMinRange, int newMaxRange)`

 * **Parameters:**
   * `image` — The image to update the dynamic range of
   * `newMinRange` — The new minimum possible value this image should be able to contain.
   * `newMaxRange` — The new maximum possible value this image should be able to contain.

## `void printIntBuffer(IntImage image)`

 * **Parameters:** `image` — The image to print.

## `void printIntImageLatexTable(IntImage image)`

 * **Parameters:** `image` — The image to print the LaTeX table of.

## `void printIntLatexTableToFile(FILE *out, IntImage image)`

 * **Parameters:**
   * `out` — File stream to print the image to.
   * `image` — The image to print the LaTeX table of.

## `void displayIntImage(IntImage image, const char *windowTitle)`

 * **Parameters:**
   * `image` — The image to view
   * `windowTitle` — The title of the window.

## `IntImage loadIntImage(const char *path)`

 * **Parameters:** `path` — The path of the image to load.
 * **Returns:** IntImage An integer image represtation of the provided file.

## `void saveIntImage(IntImage image, const char *path)`

 * **Parameters:**
   * `image` — The images to save.
   * `path` — The location to save the image at.

## `void saveIntImagePGMRaw(IntImage image, const char *path)`

 * **Parameters:**
   * `image` — The images to save.
   * `path` — The location to save the image at.

## `void saveIntImagePGMAscii(IntImage image, const char *path)`

 * **Parameters:**
   * `image` — The images to save.
   * `path` — The location to save the image at.

## `void saveIntImagePBMRaw(IntImage image, const char *path)`

 * **Parameters:**
   * `image` — The images to save.
   * `path` — The location to save the image at.

## `void saveIntImagePBMAscii(IntImage image, const char *path)`

 * **Parameters:**
   * `image` — The images to save.
   * `path` — The location to save the image at.

## `IntImage maxIntImage(IntImage imageA, IntImage imageB)`

 * **Parameters:**
   * `imageA` — First input image
   * `imageB` — Second input image
 * **Returns:** IntImage Output image where each pixel is the maximum of the corresponding pixels in the two input images

## `IntImage minIntImage(IntImage imageA, IntImage imageB)`

 * **Parameters:**
   * `imageA` — First input image
   * `imageB` — Second input image
 * **Returns:** IntImage Output image where each pixel is the minimum of the corresponding pixels in the two input images

## `IntImage addIntImage(IntImage imageA, IntImage imageB)`

 * **Parameters:**
   * `imageA` — First input image
   * `imageB` — Second input image
 * **Returns:** IntImage Output image where each pixel is the sum of the corresponding pixels in the two input images

## `IntImage subtractIntImage(IntImage imageA, IntImage imageB)`

 * **Parameters:**
   * `imageA` — First input image
   * `imageB` — Second input image
 * **Returns:** IntImage Output image where each pixel is the subtraction of the corresponding pixels in the two input images

## `IntImage multiplyIntImage(IntImage imageA, IntImage imageB)`

 * **Parameters:**
   * `imageA` — First input image
   * `imageB` — Second input image
 * **Returns:** IntImage Output image where each pixel is the multiplication of the corresponding pixels in the two input

     images

## `IntImage applyLutIntImage(IntImage image, int *LUT, int LUTsize)`

 * **Parameters:**
   * `image` — Input image
   * `LUT` — The lookup table. Maps a gray value in [minRange..maxRange] of the image to a new gray value.
   * `LUTSize` — The size of the lookup table.
 * **Returns:** IntImage Image produced from applying the LUT to the input iamge

## `IntImage distanceTransform(IntImage image, int metric, int foreground)`

 * **Parameters:**
   * `image` — The image to perform the distance transform on.
   * `metric` — The metric to use for the distance transform. Should be one of the constants: MANHATTAN, CHESSBOARD,

     EUCLID or SQEUCLID.
   * `foreground` — Pixels with this pixel value are assumed as foreground pixels in the distance transforms. Pixels

     that have different values are assumed to be background pixels.
 * **Returns:** IntImage An image containing the distances of each pixel to the corresponding provided pixel value.

## `IntImage padIntImage(IntImage image, int top, int right, int bottom, int left, int padValue)`

 * **Parameters:**
   * `image` — The image to pad.
   * `top` — Number of pixels to pad at the top.
   * `right` — Number of pixels to pad to the right.
   * `bottom` — Number of pixels to pad at the bottom.
   * `left` — Number of pixels to pad to the left.
   * `padValue` — Grey value the padded pixels should have.
 * **Returns:** IntImage The newly padded image.

## `void translateIntImage(IntImage *image, int x, int y)`

 * **Parameters:**
   * `image` — The image to translate.
   * `x` — Number of pixels to translate in the x direction.
   * `y` — Number of pixels to translate in the y direction.

## `void flipIntImageHorizontal(IntImage *image)`

 * **Parameters:** `image` — The image to flip.

## `void flipIntImageVertical(IntImage *image)`

 * **Parameters:** `image` — The image to flip.

## `Histogram createHistogram(IntImage image)`

 * **Parameters:** `image` — The image to create the histogram of.
 * **Returns:** Histogram The histogram of the image.

## `void createRgbHistograms(RgbImage image, Histogram *redHist, Histogram *greenHist, Histogram *blueHist)`

 * **Parameters:**
   * `image` — The image to create the histogram of.
   * `redHist` — Histogram of the red channel.
   * `greenHist` — Histogram of the green channel.
   * `blueHist` — Histogram of the blue channel.

## `Histogram createEmptyHistogram(int minRange, int maxRange)`

 * **Parameters:**
   * `minRange` — Minimum possible pixel value in the histogram.
   * `maxRange` — Maximum possible pixel value in the histogram.
 * **Returns:** Histogram Empy histogram with the value 0 for each pixel.

## `void freeHistogram(Histogram histogram)`

 * **Parameters:** `histogram` — The histogram for which to free the memory.

## `int getHistogramFrequency(Histogram histogram, int pixelVal)`

 * **Parameters:**
   * `histogram` — The histogram.
   * `pixelVal` — The pixelvalue for which to retrieve the frequency.
 * **Returns:** int Frequency of the pixel value.

## `void setHistogramFrequency(Histogram *histogram, int pixelVal, int freq)`

 * **Parameters:**
   * `histogram` — The histogram.
   * `pixelVal` — The pixel value for which to set the frequency.
   * `freq` — The frequency the provided pixel value should have.

## `void incrementHistogramFrequency(Histogram *histogram, int pixelVal)`

 * **Parameters:**
   * `histogram` — The histogram.
   * `pixelVal` — The pixel value to increment.

## `void printHistogram(Histogram histogram)`

 * **Parameters:** `histogram` — The histogram to print.

## `void getHistogramRange(Histogram histogram, int *minRange, int *maxRange)`

 * **Parameters:**
   * `histogram` — The histogram to retrieve the dynamic range of.
   * `minRange` — The value of the minimum bin in the histogram will be put here.
   * `maxRange` — The value of the maximum bin in the histogram will be put here.

## `RgbImage allocateRgbImage(int width, int height, int minValue, int maxValue)`

 * **Parameters:**
   * `width` — The width of the image in pixels.
   * `height` — The height of the image in pixels.
   * `minValue` — The minimum possible value a channel in this image should be able to contain.
   * `maxValue` — The maximum possible value a channel in this image should be able to contain.
 * **Returns:** RgbImage A newly allocated RgbImage. Note that you should free the resulting image when you are done with it.

## `RgbImage allocateDefaultRgbImage(int width, int height)`

 * **Parameters:**
   * `width` — The width of the image in pixels.
   * `height` — The height of the image in pixels.
 * **Returns:** RgbImage A newly allocated IntImage. Note that you should free the resulting image when you are done with it.

## `RgbImage allocateFromRgbImage(RgbImage image)`

 * **Parameters:** `image` — The image whose properties to copy.
 * **Returns:** RgbImage A newly allocated RgbImage.

## `RgbImage copyRgbImage(RgbImage image)`

 * **Parameters:** `image` — The image to copy.
 * **Returns:** RgbImage A copy of the provided image.

## `RgbImage allocateRgbImageGrid(int minX, int maxX, int minY, int maxY, int minValue, int maxValue)`

 * **Parameters:**
   * `minX` — The start of the image domain in the x direction.
   * `maxX` — The end of the image domain in the x direction.
   * `minY` — The start of the image domain in the y direction.
   * `maxY` — The end of the image domain in the y direction.
   * `minValue` — The minimum possible value this image should be able to contain.
   * `maxValue` — The maximum possible value this image should be able to contain.
 * **Returns:** RgbImage A newly allocated RgbImage. Note that you should free the resulting image when you are done with it.

## `RgbImage allocateRgbImageGridDomain(ImageDomain domain, int minValue, int maxValue)`

 * **Parameters:**
   * `domain` — The domain the image should have.
   * `minValue` — The minimum possible value this image should be able to contain.
   * `maxValue` — The maximum possible value this image should be able to contain.
 * **Returns:** RgbImage A newly allocated RgbImage. Note that you should free the resulting image when you are done with it.

## `void freeRgbImage(RgbImage image)`

 * **Parameters:** `image` — The image for which to free the memory.

## `ImageDomain getRgbImageDomain(RgbImage image)`

 * **Parameters:** `image` — The image from which to retrieve the domain.
 * **Returns:** ImageDomain The domain of the image.

## `void getRgbDynamicRange(RgbImage image, int *minRange, int *maxRange)`

 * **Parameters:**
   * `image` — The image from which to retrieve the dynamic range.
   * `minRange` — The minimum possible value a channel in this image is able to contain will be put here.
   * `maxRange` — The maximum possible value a channel in this image is able to contain will be put here.

## `void getRgbPixel(RgbImage image, int x, int y, int *r, int *g, int *b)`

 * **Parameters:**
   * `image` — The image from which to retrieve the rgb value.
   * `x` — The x coordinate of the pixel to retrieve.
   * `y` — The y coordinate of the pixel to retrieve.
   * `r` — The red channel value at (x,y) will be put here.
   * `g` — The green channel value at (x,y) will be put here.
   * `b` — The blue channel value at (x,y) will be put here.

## `void getRgbPixelI(RgbImage image, int x, int y, int *r, int *g, int *b)`

 * **Parameters:**
   * `image` — The image from which to retrieve the rgb value.
   * `x` — The x coordinate of the pixel to retrieve.
   * `y` — The y coordinate of the pixel to retrieve.
   * `r` — The red channel value at (x,y) will be put here.
   * `g` — The green channel value at (x,y) will be put here.
   * `b` — The blue channel value at (x,y) will be put here.

## `void setRgbPixel(RgbImage *image, int x, int y, int r, int g, int b)`

 * **Parameters:**
   * `image` — The image from which to retrieve the rgb value.
   * `x` — The x coordinate of the pixel to retrieve.
   * `y` — The y coordinate of the pixel to retrieve.
   * `r` — The red channel value at (x,y).
   * `g` — The green channel value at (x,y).
   * `b` — The blue channel value at (x,y).

## `void setRgbPixelI(RgbImage *image, int x, int y, int r, int g, int b)`

 * **Parameters:**
   * `image` — The image from which to retrieve the rgb value.
   * `x` — The x coordinate of the pixel to retrieve.
   * `y` — The y coordinate of the pixel to retrieve.
   * `r` — The red channel value at (x,y).
   * `g` — The green channel value at (x,y).
   * `b` — The blue channel value at (x,y).

## `void setAllRgbPixels(RgbImage *image, int r, int g, int b)`

 * **Parameters:**
   * `image` — The image in which to set all the rgb values.
   * `r` — The red channel value to put in the image.
   * `g` — The green channel value to put in the image.
   * `b` — The blue channel value to put in the image.

## `void printRgbBuffer(RgbImage image)`

 * **Parameters:** `image` — The image to print.

## `void printRgbImageLatexTable(RgbImage image)`

 * **Parameters:** `image` — The image to print the LaTeX table of.

## `void printRgbLatexTableToFile(FILE *out, RgbImage image)`

 * **Parameters:**
   * `out` — File stream to print the image to.
   * `image` — The image to print the LaTeX table of.

## `void displayRgbImage(RgbImage image, const char *windowTitle)`

 * **Parameters:**
   * `image` — The image to view
   * `windowTitle` — The title of the window.

## `RgbImage loadRgbImage(const char *path)`

 * **Parameters:** `path` — The path of the image to load.
 * **Returns:** RgbImage An integer image represtation of the provided file.

## `void saveRgbImage(RgbImage image, const char *path)`

 * **Parameters:**
   * `image` — The images to save.
   * `path` — The location to save the image at.

## `void saveRgbImagePPMRaw(RgbImage image, const char *path)`

 * **Parameters:**
   * `image` — The images to save.
   * `path` — The location to save the image at.

## `void saveRgbImagePPMAscii(RgbImage image, const char *path)`

 * **Parameters:**
   * `image` — The images to save.
   * `path` — The location to save the image at.

## `RgbImage maxRgbImage(RgbImage imageA, RgbImage imageB)`

 * **Parameters:**
   * `imageA` — First input image
   * `imageB` — Second input image
 * **Returns:** RgbImage Output image where each pixel is the maximum of the corresponding pixels in the two input images

## `RgbImage minRgbImage(RgbImage imageA, RgbImage imageB)`

 * **Parameters:**
   * `imageA` — First input image
   * `imageB` — Second input image
 * **Returns:** IntImage Output image where each pixel is the minimum of the corresponding pixels in the two input images

## `RgbImage addRgbImage(RgbImage imageA, RgbImage imageB)`

 * **Parameters:**
   * `imageA` — First input image
   * `imageB` — Second input image
 * **Returns:** IntImage Output image where each pixel is the sum of the corresponding pixels in the two input images

## `RgbImage subtractRgbImage(RgbImage imageA, RgbImage imageB)`

 * **Parameters:**
   * `imageA` — First input image
   * `imageB` — Second input image
 * **Returns:** IntImage Output image where each pixel is the subtraction of the corresponding pixels in the two input images

## `RgbImage multiplyRgbImage(RgbImage imageA, RgbImage imageB)`

 * **Parameters:**
   * `imageA` — First input image
   * `imageB` — Second input image
 * **Returns:** IntImage Output image where each pixel is the multiplication of the corresponding pixels in the two input

     images

## `RgbImage applyLutRgbImage(RgbImage image, int **LUT, int LUTsize)`

 * **Parameters:**
   * `image` — Input image
   * `LUT` — The lookup table. Maps a gray value in [minRange..maxRange] of the image to a new gray value.
   * `LUTSize` — The size of the lookup table.
 * **Returns:** IntImage Image produced from applying the LUT to the input iamge

## `RgbImage padRgbImage(RgbImage image, int top, int right, int bottom, int left, int r, int g, int b)`

 * **Parameters:**
   * `image` — The image to pad.
   * `top` — Number of pixels to pad at the top.
   * `right` — Number of pixels to pad to the right.
   * `bottom` — Number of pixels to pad at the bottom.
   * `left` — Number of pixels to pad to the left.
   * `r` — Value the red channel of the padded pixels should have.
   * `g` — Value the green channel of the padded pixels should have.
   * `b` — Value the blue channel of the padded pixels should have.
 * **Returns:** RgbImage The newly padded image.

## `void translateRgbImage(RgbImage *image, int x, int y)`

 * **Parameters:**
   * `image` — The image to translate.
   * `x` — Number of pixels to translate in the x direction.
   * `y` — Number of pixels to translate in the y direction.

## `void flipRgbImageHorizontal(RgbImage *image)`

 * **Parameters:** `image` — The image to flip.

## `void flipRgbImageVertical(RgbImage *image)`

 * **Parameters:** `image` — The image to flip.

## `ComplexImage allocateComplexImage(int width, int height)`

 * **Parameters:**
   * `width` — The width of the image in pixels.
   * `height` — The height of the image in pixels.
 * **Returns:** ComplexImage A newly allocated ComplexImage. Note that you should free the resulting image when you are done

     with it.

## `ComplexImage allocateFromComplexImage(ComplexImage image)`

 * **Parameters:** `image` — The image whose properties to copy.
 * **Returns:** ComplexImage A newly allocated DoubleImage.

## `ComplexImage copyComplexImage(ComplexImage image)`

 * **Parameters:** `image` — The image to copy
 * **Returns:** ComplexImage A copy of the provided image

## `ComplexImage allocateComplexImageGrid(int minX, int maxX, int minY, int maxY)`

 * **Parameters:**
   * `minX` — The start of the image domain in the x direction.
   * `maxX` — The end of the image domain in the x direction.
   * `minY` — The start of the image domain in the y direction.
   * `maxY` — The end of the image domain in the y direction.
 * **Returns:** ComplexImage A newly allocated ComplexImage. Note that you should free the resulting image when you are done

     with it.

## `ComplexImage allocateComplexImageGridDomain(ImageDomain domain)`

 * **Parameters:** `domain` — Domain the image should have
 * **Returns:** ComplexImage A newly allocated ComplexImage. Note that you should free the resulting image when you are done

     with it.

## `void freeComplexImage(ComplexImage image)`

 * **Parameters:** `image` — The image for which to free the memory.

## `ImageDomain getComplexImageDomain(ComplexImage image)`

 * **Parameters:** `image` — The image from which to retrieve the domain.
 * **Returns:** ImageDomain The domain of the image.

## `void getComplexMinMax(ComplexImage image, double *minimalValue, double *maximalValue)`

 * **Parameters:**
   * `image` — The image in which to find the minimum and maximum values.
   * `minimalValue` — The resulting minimal value will be put here.
   * `maximalValue` — The resulting maximal value will be put here.

## `double complex getComplexPixel(ComplexImage image, int x, int y)`

 * **Parameters:**
   * `image` — The image from which to retrieve the pixel value.
   * `x` — The x coordinate of the pixel to retrieve.
   * `y` — The y coordinate of the pixel to retrieve.
 * **Returns:** double complex The complex value at (x,y).

## `double complex getComplexPixelI(ComplexImage image, int x, int y)`

 * **Parameters:**
   * `image` — The image from which to retrieve the pixel value.
   * `x` — The x coordinate of the pixel to retrieve.
   * `y` — The y coordinate of the pixel to retrieve.
 * **Returns:** double complex The complex value at (x,y).

## `void setComplexPixel(ComplexImage *image, int x, int y, double complex complexValue)`

 * **Parameters:**
   * `image` — The image in which to set the pixel value.
   * `x` — The x coordinate of the pixel to set.
   * `y` — The y coordinate of the pixel to set.
   * `complexValue` — The complex value to put at (x,y).

## `void setComplexPixelI(ComplexImage *image, int x, int y, double complex complexValue)`

 * **Parameters:**
   * `image` — The image in which to set the pixel value.
   * `x` — The x coordinate of the pixel to set.
   * `y` — The y coordinate of the pixel to set.
   * `complexValue` — The complex value to put at (x,y).

## `void setAllComplexPixels(ComplexImage *image, double complex complexValue)`

 * **Parameters:**
   * `image` — The image in which to set all the pixel values.
   * `complexValue` — The complex value to put in the image.

## `void printComplexBuffer(ComplexImage image)`

 * **Parameters:** `image` — The image to print.

## `void printComplexImageLatexTable(ComplexImage image)`

 * **Parameters:** `image` — The image to print the LaTeX table of.

## `void printComplexLatexTableToFile(FILE *out, ComplexImage image)`

 * **Parameters:**
   * `out` — File stream to print the image to.
   * `image` — The image to print the LaTeX table of.

## `void displayComplexImage(ComplexImage image, const char *windowTitle)`

 * **Parameters:**
   * `image` — The image to view
   * `windowTitle` — The title of the window.

## `void saveComplexImage(ComplexImage image, const char *path)`

 * **Parameters:**
   * `image` — The images to save.
   * `path` — The location to save the image at.

## `void saveComplexImagePGMRaw(ComplexImage image, const char *path)`

 * **Parameters:**
   * `image` — The images to save.
   * `path` — The location to save the image at.

## `void saveComplexImagePGMAscii(ComplexImage image, const char *path)`

 * **Parameters:**
   * `image` — The images to save.
   * `path` — The location to save the image at.

## `ComplexImage fft2D(IntImage image)`

 * **Parameters:** `image` — The input image
 * **Returns:** ComplexImage The fourier transform of the input image.

## `ComplexImage fft2DDouble(DoubleImage image)`

 * **Parameters:** `image` — The input image
 * **Returns:** ComplexImage The fourier transform of the input image.

## `IntImage ifft2D(ComplexImage image)`

 * **Parameters:** `image` — The input complex image
 * **Returns:** IntImage The inverse fourier transform of the input complex image.

## `DoubleImage ifft2DDouble(ComplexImage image)`

 * **Parameters:** `image` — The input complex image
 * **Returns:** DoubleImage The inverse fourier transform of the input complex image.

## `ComplexImage multiplyComplexImage(ComplexImage imageA, ComplexImage imageB)`

 * **Parameters:**
   * `imageA` — First input image
   * `imageB` — Second input image
 * **Returns:** ComplexImage Output image where each pixel is the multiplication of the corresponding pixels in the two input

     images

## `void fft2Dshift(ComplexImage *image)`

 * **Parameters:** `image` — The input complex image

## `void ifft2Dshift(ComplexImage *image)`

 * **Parameters:** `image` — The input complex image

## `DoubleImage allocateDoubleImage(int width, int height, double minValue, double maxValue)`

 * **Parameters:**
   * `width` — The width of the image in pixels.
   * `height` — The height of the image in pixels.
 * **Returns:** DoubleImage A newly allocated DoubleImage. Note that you should free the resulting image when you are done

     with it.

## `DoubleImage copyDoubleImage(DoubleImage image)`

 * **Parameters:** `image` — The image to copy
 * **Returns:** DoubleImage A copy of the provided image

## `DoubleImage allocateDoubleImageGrid(int minX, int maxX, int minY, int maxY, double minValue, double maxValue)`

 * **Parameters:**
   * `minX` — The start of the image domain in the x direction.
   * `maxX` — The end of the image domain in the x direction.
   * `minY` — The start of the image domain in the y direction.
   * `maxY` — The end of the image domain in the y direction.
 * **Returns:** DoubleImage A newly allocated DoubleImage. Note that you should free the resulting image when you are done

     with it.

## `DoubleImage allocateDoubleImageGridDomain(ImageDomain domain, double minValue, double maxValue)`

 * **Parameters:** `domain` — Domain the image should have
 * **Returns:** DoubleImage A newly allocated DoubleImage. Note that you should free the resulting image when you are done

     with it.

## `DoubleImage allocateDefaultDoubleImage(int width, int height)`

 * **Parameters:**
   * `width` — The width of the image in pixels.
   * `height` — The height of the image in pixels.
 * **Returns:** DoubleImage A newly allocated DoubleImage. Note that you should free the resulting image when you are done

     with it.

## `DoubleImage allocateFromDoubleImage(DoubleImage image)`

 * **Parameters:** `image` — The image whose properties to copy.
 * **Returns:** DoubleImage A newly allocated DoubleImage.

## `void freeDoubleImage(DoubleImage image)`

 * **Parameters:** `image` — The image for which to free the memory.

## `void getDoubleDynamicRange(DoubleImage image, double *minRange, double *maxRange)`

 * **Parameters:**
   * `image` — The image from which to retrieve the dynamic range.
   * `minRange` — The minimum possible value this image is able to contain will be put here.
   * `maxRange` — The maximum possible value this image is able to contain will be put here.

## `ImageDomain getDoubleImageDomain(DoubleImage image)`

 * **Parameters:** `image` — The image from which to retrieve the domain.
 * **Returns:** ImageDomain The domain of the image.

## `void getDoubleMinMax(DoubleImage image, double *minimalValue, double *maximalValue)`

 * **Parameters:**
   * `image` — The image in which to find the minimum and maximum values.
   * `minimalValue` — The resulting minimal value will be put here.
   * `maximalValue` — The resulting maximal value will be put here.

## `double getDoublePixel(DoubleImage image, int x, int y)`

 * **Parameters:**
   * `image` — The image from which to retrieve the pixel value.
   * `x` — The x coordinate of the pixel to retrieve.
   * `y` — The y coordinate of the pixel to retrieve.
 * **Returns:** double The value at (x,y).

## `double getDoublePixelI(DoubleImage image, int x, int y)`

 * **Parameters:**
   * `image` — The image from which to retrieve the pixel value.
   * `x` — The x coordinate of the pixel to retrieve.
   * `y` — The y coordinate of the pixel to retrieve.
 * **Returns:** double The double value at (x,y).

## `void setDoublePixel(DoubleImage *image, int x, int y, double val)`

 * **Parameters:**
   * `image` — The image in which to set the pixel value.
   * `x` — The x coordinate of the pixel to set.
   * `y` — The y coordinate of the pixel to set.
   * `val` — The double value to put at (x,y).

## `void setDoublePixelI(DoubleImage *image, int x, int y, double val)`

 * **Parameters:**
   * `image` — The image in which to set the pixel value.
   * `x` — The x coordinate of the pixel to set.
   * `y` — The y coordinate of the pixel to set.
   * `val` — The double value to put at (x,y).

## `void setAllDoublePixels(DoubleImage *image, double val)`

 * **Parameters:**
   * `image` — The image in which to set all the pixel values.
   * `val` — The double value to put in the image.

## `void printDoubleBuffer(DoubleImage image)`

 * **Parameters:** `image` — The image to print.

## `void printDoubleImageLatexTable(DoubleImage image)`

 * **Parameters:** `image` — The image to print the LaTeX table of.

## `void printDoubleLatexTableToFile(FILE *out, DoubleImage image)`

 * **Parameters:**
   * `out` — File stream to print the image to.
   * `image` — The image to print the LaTeX table of.

## `DoubleImage int2DoubleImg(IntImage image)`

 * **Parameters:** `image` — The IntImage to convert.
 * **Returns:** DoubleImage The double version of the IntImage

## `IntImage double2IntImg(DoubleImage image)`

 * **Parameters:** `image` — The DoubleImage to convert.
 * **Returns:** IntImage The double version of the DoubleImage
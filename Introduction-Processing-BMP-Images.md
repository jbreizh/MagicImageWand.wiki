## Processing BMP Images

The images can be either 144 or 288 pixels in height. They must be rotated 90 degrees CCW and saved as 24bit color in Windows byte order. They can have as many pixels as desired for the width. The easiest way to build an image is to create the image as 144/288 pixels tall and as wide as needed. Remember that black will be transparent in the final image. Once the image looks good it can be rotated 90 degrees CCW and saved as a 24-bit bmp file. The bmp file is then saved to the micro-SD card.

The MIW will down convert from 288 to 144 if you are using a single LED strip with 288 pixel tall images.

Here is a website that will convert images into the correct format.

<https://www.essl.de/static/lighty/>

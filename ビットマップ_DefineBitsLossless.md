## DefineBitsLossless

Defines a lossless bitmap character that contains RGB bitmap data compressed with ZLIB. The data format used
by the ZLIB library is described by Request for Comments (RFCs) documents 1950 to 1952.
Two kinds of bitmaps are supported. Colormapped images define a colormap of up to 256 colors, each
represented by a 24-bit RGB value, and then use 8-bit pixel values to index into the colormap. Direct images
store actual pixel color values using 15 bits (32,768 colors) or 24 bits (about 17 million colors).
The minimum file format version for this tag is SWF 2.

|Field|Type|Comment|
| --- | --- | --- |
|Header|RECORDHEADER (long)|Tag type = 20|
|CharacterID|UI16|ID for this character|
|BitmapFormat|UI8|Format of compressed data:<br>3 = 8-bit colormapped image<br>4 = 15-bit RGB image<br>5 = 24-bit RGB image|
|BitmapWidth|UI16|Width of bitmap image|
|BitmapHeight|UI16|Height of bitmap image|
|BitmapColorTableSize|If BitmapFormat = 3<br>UI8; Otherwise absent|This value is one less than the actual<br>number of colors in the color table,<br>allowing for up to 256 colors.|
|ZlibBitmapData|If BitmapFormat = 3, COLORMAPDATA<br>If BitmapFormat = 4 or 5, BITMAPDATA|ZLIB compressed bitmap data|

The COLORMAPDATA and BITMAPDATA structures contain image data. These structures are each compressed as a single block of data. Their layouts before compression follow.

__Note__: Row widths in the pixel data fields of these structures must be rounded up to the next 32-bit word
boundary.
For example, an 8-bit image that is 253 pixels wide must be padded out to 256 bytes per line.
To determine the appropriate padding, make sure to take into account the actual size of the individual pixel structures; 15-bit pixels occupy 2 bytes and 24-bit pixels occupy 4 bytes (see PIX15 and PIX24).

__COLORMAPDATA__

|Field|Type|Comment|
| --- | --- | --- |
|ColorTableRGB|RGB[color table size]|Defines the mapping from color indices to RGB values. Number of RGB values is BitmapColorTableSize + 1.|
|ColormapPixelData|UI8[image data size]|Array of color indices. Number of entries is BitmapWidth * BitmapHeight, subject to padding (see note preceding this table).|

__BITMAPDATA__

|Field|Type|Comment|
| --- | --- | --- |
|BitmapPixelData|If BitmapFormat = 4, PIX15[image data size] If BitmapFormat = 5, PIX24[image data size]|Array of pixel colors. Number of entries is BitmapWidth * BitmapHeight, subject to padding (see note above).|

__PIX15__

|Field|Type|Comment|
| --- | --- | --- |
|Pix15Reserved|UB[1]|Always 0|
|Pix15Red|UB[5]|Red value|
|Pix15Green|UB[5]|Green value|
|Pix15Blue|UB[5]|Blue value|

__PIX24__

|Field|Type|Comment|
| --- | --- | --- |
|Pix24Reserved|UI8|Always 0|
|Pix24Red|UI8|Red value|
|Pix24Green|UI8|Green value|
|Pix24Blue|UI8|Blue value|


### 移動 
* 前のページ : [DefineBitsJPEG3](ビットマップ_DefineBitsJPEG3)
* 次のページ : [DefineBitsLossless2](ビットマップ_DefineBitsLossless2)


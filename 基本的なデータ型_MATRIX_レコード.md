#  MATRIX レコード

### MATRIX record

The MATRIX record represents a standard 2x3 transformation matrix of the sort commonly used in 2D graphics.
It is used to describe the scale, rotation, and translation of a graphic object. The MATRIX record must be byte aligned.

|Field|Type|Comment|
| --- | --- | --- |
|HasScale|UB[1]|Has scale values if equal to 1|
|NScaleBits|If HasScale = 1, UB[5]|Bits in each scale value field|
|ScaleX|If HasScale = 1, FB[NScaleBits]|x scale value|
|ScaleY|If HasScale = 1, FB[NScaleBits]|y scale value|
|HasRotate|UB[1]|Has rotate and skew values if equal to 1|
|NRotateBits|If HasRotate = 1, UB[5]|Bits in each rotate value field|
|RotateSkew0|If HasRotate = 1, FB[NRotateBits]|First rotate and skew value|
|RotateSkew1|If HasRotate = 1, FB[NRotateBits]|Second rotate and skew value|
|NTranslateBits|UB[5]|Bits in each translate value field|
|TranslateX|SB[NTranslateBits]|x translate value in twips|
|TranslateY|SB[NTranslateBits]|y translate value in twips|


The ScaleX, ScaleY, RotateSkew0 and RotateSkew1 fields are stored as 16.16 fixed-point values. The TranslateX and TranslateY values are stored as signed values in twips.
The MATRIX record is optimized for common cases such as a matrix that performs a translation only. In this case, the HasScale and HasRotate flags are zero, and the matrix only contains the TranslateX and TranslateY fields.
The mapping from the MATRIX fields to the 2x3 matrix is as follows:

```
ScaleX       RotateSkew0
RotateSkew1  ScaleY
TranslateX   TranslateY
```

For any coordinates (x, y), the transformed coordinates (x', y') are calculated as follows:

```
x' = x * ScaleX + y * RotateSkew1 + TranslateX
y' = x * RotateSkew0 + y * ScaleY + TranslateY
```


|~|ScaleX|RotateSkew0|RotateSkew1|ScaleY|
| --- | --- | --- | --- | --- |
|Rotation|Cosine|Sine|Negative|sine|Cosine|
|Scaling|Horizontal scaling component|Nothing|Nothing|Vertical scaling component|
|Shear|Nothing|Horizontal proportionality constant|Vertical proportionality constant|Nothing|
|Reflection|Horizontal reflection component|Nothing|Nothing|Vertical reflection component|

The following table describes how the members of the matrix are used for each type of operation:

### 移動
* 前のページ : [矩形レコード](基本的なデータ型_矩形レコード)
* 次のページ : [色変換レコード](基本的なデータ型_色変換レコード)

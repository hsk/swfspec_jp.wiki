##  MATRIX レコード

<!-- The MATRIX record represents a standard 2x3 transformation matrix of the sort commonly used in 2D graphics. -->
<!-- It is used to describe the scale, rotation, and translation of a graphic object. -->
<!-- The MATRIX record must be byte aligned. -->

MATRIXレコードは、一般的に、2Dグラフィックスで使用される種類の標準2×3変換行列を表す。
これは、グラフィックオブジェクトのスケール、回転、および変換を記述するために使用される。
MATRIXレコードはバイトアラインする必要があります。

|フィールド|型|コメント|
| --- | --- | --- |
|HasScale|UB[1]|1の場合scale値を持つ|
|NScaleBits|HasScale = 1の場合、 UB[5]|各scale値フィールドのビット|
|ScaleX|HasScale = 1の場合、FB[NScaleBits]|x scale 値|
|ScaleY|HasScale = 1の場合、FB[NScaleBits]|y scale 値|
|HasRotate|UB[1]|1の場合rotateとskew値を持つ|
|NRotateBits|HasRotate = 1の場合 UB[5]|各rotate値フィールドのビット|
|RotateSkew0|HasRotate = 1の場合 FB[NRotateBits]|最初のrotateとskew値|
|RotateSkew1|HasRotate = 1の場合 FB[NRotateBits]|２つ目のrotateとskew値|
|NTranslateBits|UB[5]|各translate値フィールドのビット|
|TranslateX|SB[NTranslateBits]|twipsでのx translate 値|
|TranslateY|SB[NTranslateBits]|twipsでのy translate 値|


<!--  The ScaleX, ScaleY, RotateSkew0 and RotateSkew1 fields are stored as 16.16 fixed-point values. -->
<!--  The TranslateX and TranslateY values are stored as signed values in twips. -->
<!--  The MATRIX record is optimized for common cases such as a matrix that performs a translation only. -->
<!--  In this case, the HasScale and HasRotate flags are zero, and the matrix only contains the TranslateX and TranslateY fields. -->
<!--  The mapping from the MATRIX fields to the 2x3 matrix is as follows: -->

ScaleX、ScaleY、RotateSkew0、RotateSkew1フィールドは16.16固定小数点値として保存されます。
TranslateXとTranslateYの値はtwip単位で符号付きの値として保存されます。
MATRIXレコードは、唯一の変換を行うマトリックスとして一般的なケースのために最適化されています。
この場合、HasScaleとHasRotateフラグはゼロであり、行列だけ移動Xと移動Yのフィールドが含まれています。
次のように2×3行列にMATRIXフィールドからのマッピングは次のとおりです。

```
ScaleX       RotateSkew0
RotateSkew1  ScaleY
TranslateX   TranslateY
```

<!-- For any coordinates (x, y), the transformed coordinates (x', y') are calculated as follows: -->

次のように任意の座標（x、y）は、変換された座標（x'、y'）に変換される:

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

<!-- The following table describes how the members of the matrix are used for each type of operation: -->

以下の表は、マトリックスのメンバーが各種動作のために使用される方法を説明します:

### 移動
* 前のページ : [矩形レコード](基本的なデータ型_矩形レコード)
* 次のページ : [色変換レコード](基本的なデータ型_色変換レコード)

## VP6 FLV video packet 

### VP6FLVVIDEOPACKET 

|フィールド|型|コメント|
| --- | --- | --- |
|HorizontalAdjustment|UB[4]|Number of pixels to subtract<br>from the total width. The<br>resulting width is used on the<br>stage, and the rightmost pixels<br>of the video is cropped.|
|VerticalAdjustment|UB[4]|Number of pixels to subtract<br>from the total height. The<br>resulting height is used on the<br>stage, and the rightmost pixels<br>of the video is cropped.|
|Data|UI8[n]|Raw VP6 video stream data|

## VP6 FLV Alpha video packet 

### VP6FLVALPHAVIDEOPACKET 

|フィールド|型|コメント|
| --- | --- | --- |
|Data|UI8[n]|Raw VP6 video stream data|

## VP6 SWF Alpha video packet 

### VP6SWFALPHAVIDEOPACKET 

|フィールド|型|コメント|
| --- | --- | --- |
|OffsetToAlpha|UI24|Offset in bytes to the alpha<br>channel video data|
|Data|UI8[OffsetToAlpha]|Raw VP6 video stream data<br>representing the color channels|
|AlphaData|UI8[n]|Raw VP6 video stream data<br>representing the alpha channel|

### 移動 
* 前のページ : [Screen Video V2 ビットストリームフォーマット](ビデオ_Screen_Video_V2_ビットストリームフォーマット)
* 次のページ : [SWF ビデオタグ](ビデオ_SWF_ビデオタグ)

## MP3 圧縮


### MP3 sound data

MP3 sound data is described in the following table:

|Field|Type|Comment|
| --- | --- | --- |
|SeekSamples|SI16|Number of samples to skip.|
|Mp3Frames|MP3FRAME[zero or more]|Array of MP3 frames.|

For an explanation of the the SeekSamples field, see “Frame subdivision for streaming sound”.
Note: For event sounds, SeekSamples is limited to specifying initial latency.

### MP3 frame

The MP3FRAME record corresponds exactly to an MPEG audio frame that you would find in an MP3 music file.
The first 32 bits of the frame contain header information, followed by an array of bytes, which are the encoded audio samples.

|Field|Type|Comment|
| --- | --- | --- |
|Syncword|UB[11]|Frame sync. All bits must be set.|
|MpegVersion|UB[2]|MPEG2.5 is an extension to MPEG2 that handles very low bitrates, allowing the use of lower sampling frequencies. 0 = MPEG Version 2.5; 1 = reserved; 2 = MPEG Version 2; 3 = MPEG Version 1|
|Layer|UB[2]|Layer is always equal to 1 for MP3 headers in SWF files. The “3” in MP3 refers to the Layer, not the MpegVersion.: 0 = reserved; 1 = Layer III; 2 = Layer II; 3 = Layer I|
|ProtectionBit|UB[1]|If ProtectionBit == 0, a 16-bit CRC follows the header: 0 = Protected by CRC; 1 = Not protected|
|Bitrate|UB[4]|Bitrates are in thousands of bits per second. For example, 128 means 128000 bps.|
|SamplingRate|UB[2]|Sampling rate in Hz. <br>Value MPEG1 MPEG2.x<br>MPEG2.5<br>---------------------<br>0 44100 22050 11025<br>1 48000 24000 12000<br>2 32000 16000 8000<br>-- -- --|
|PaddingBit|UB[1]|Padding is used to fit the bitrate exactly. 0 = frame is not padded; 1 = frame is padded with one extra slot|
|Reserved|UB[1]|~|
|ChannelMode|UB[2]|Dual-channel files are made of two independent mono channels. Each one uses exactly half the bitrate of the file. 0 = Stereo; 1 = Joint stereo (Stereo); 2 = Dual channel; 2 = Single channel (Mono)|
|ModeExtension|UB[2]|~|
|Copyright|UB[1]|0 = Audio is not copyrighted; 1 = Audio is copyrighted|
|Original|UB[1]|0 = Copy of original media; 1 = Original media|
|Emphasis|UB[2]|0 = none; 1 = 50/15 ms; 2 = reserved; 3 = CCIT J.17|
|SampleData|UB[size of sample data*]|The encoded audio samples|

\* The size of the sample data is calculated like this (using integer arithmetic):

	Size = (((MpegVersion == MPEG1 ? 144 : 72) * Bitrate) / SamplingRate) + PaddingBit - 4

For example: The size of the sample data for an MPEG1 frame with a Bitrate of 128000, a SamplingRate of 44100, and PaddingBit of 1 is:

	Size = (144 * 128000) / 44100 + 1 – 4 = 414 bytes

### 移動
* 前のページ : [ADPCM 圧縮](サウンド_ADPCM_圧縮)
* 次のページ : [Nellymoser 圧縮](サウンド_Nellymoser_圧縮)

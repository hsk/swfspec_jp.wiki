## FileAttributes

The FileAttributes tag defines characteristics of the SWF file. This tag is required for SWF 8 and later and must be
the first tag in the SWF file. Additionally, the FileAttributes tag can optionally be included in all SWF file versions.
The HasMetadata flag identifies whether the SWF file contains the Metadata tag. Flash Player does not care
about this bit field or the related tag but it is useful for search engines.
The UseNetwork flag signifies whether Flash Player should grant the SWF file local or network file access if the
SWF file is loaded locally. The default behavior is to allow local SWF files to interact with local files only, and not
with the network. However, by setting the UseNetwork flag, the local SWF can forfeit its local file system access
in exchange for access to the network. Any version of SWF can use the UseNetwork flag to set the file access for
locally loaded SWF files that are running in Flash Player 8 or later.
The minimum file format version is SWF 8.

|Field|Type|Comment|
| --- | --- | --- |
|Header|RECORDHEADER|Tag type = 69|
|Reserved|UB[1]|Must be 0|
|UseDirectBlit (see note following table)|UB[1]|If 1, the SWF file uses hardware acceleration to blit graphics to the screen, where such acceleration is available. If 0, the SWF file will not use hardware accelerated graphics facilities. Minimum file version is 10.|
|UseGPU (see note following table)|UB[1]|If 1, the SWF file uses GPU compositing features when drawing graphics, where such acceleration is available. If 0, the SWF file will not use hardware accelerated graphics facilities. Minimum file version is 10.|
|HasMetadata|UB[1]|If 1, the SWF file contains the Metadata tag. If 0, the SWF file does not contain the Metadata tag.|
|ActionScript3|UB[1]|If 1, this SWF uses ActionScript 3.0. If 0, this SWF uses ActionScript 1.0 or 2.0. Minimum file format version is 9.|
|Reserved|UB[2]|Must be 0|
|UseNetwork UB[1] If 1, this SWF file is given network file access when loaded locally. If 0, this SWF file is given local file access when loaded locally.|
|Reserved|UB[24]|Must be 0|

The UseDirectBlit and UseGPU flags are relevant only when a SWF file is playing in the standalone Flash Player.
When a SWF file plays in a web browser plug-in, UseDirectBlit is equivalent to specifying a wmode of “direct” in
the tags that embed the SWF inside the HTML page, while UseGPU is equivalent to a wmode of “gpu”.


### 移動 
* 前のページ : [SetTabIndex](制御タグ_SetTabIndex)
* 次のページ : [ImportAssets2](制御タグ_ImportAssets2)

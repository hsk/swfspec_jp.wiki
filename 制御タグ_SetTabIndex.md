## SetTabIndex

<!-- Flash Player maintains a concept of tab order of the interactive and textual objects displayed. -->
<!-- Tab order is used both for actual tabbing and, in SWF 6 and later, to determine the order in which objects are exposed to accessibility aids (such as screen readers). -->
<!-- The SWF 7 SetTabIndex tag sets the index of an object within the tab order. -->

Flash Playerは、表示されたインタラクティブなテキストオブジェクトのタブ順序の概念を維持します。
タブ順序は、オブジェクトが（スクリーンリーダーなど）アクセシビリティ補助に露出される順序を決定するために、SWF6以降で実際のタブ移動のための、両方に使用される。
SWF7 SetTabIndexタグは、タブオーダー内のオブジェクトのインデックスを設定します。


<!-- If no character is currently placed at the specified depth, this tag is ignored. -->

キャラクタが現在指定された深度に配置されていない場合、このタグは無視される。


<!--  You can also use using the ActionScript tabIndex property to establish tab ordering, but this does not provide a way to set a tab index for a static text object, because the player does not provide a scripting reflection of static text objects. -->
<!--  Fortunately, this is not a problem for the purpose of tabbing, because static text objects are never actually tab stops. -->
<!--  However, this is a problem for the purpose of accessibility ordering, because static text objects are exposed to accessibility aids. -->
<!--  When generating SWF content that is intended to be accessible and contains static text objects, the SetTabIndex tag is more useful than the tabIndex property. -->
<!--  The minimum file format version is SWF 7. -->

また、タブ順序を確立するために、ActionScriptのtabIndexプロパティを使って使用することができますが、これは、プレイヤーが静的なテキストオブジェクトのスクリプティングリフレクションを提供しないため、静的なテキストオブジェクトのタブインデックスを設定するための方法を提供していません。
静的なテキストオブジェクトが実際にタブストップされることはないので、幸いなことに、これは、タブ移動する目的では問題になりません。
静的テキストオブジェクトがアクセシビリティ補助にさらされているので、これは、アクセシビリティ順序付けの目的では問題がある。
アクセス可能であることを意図し、静的テキストオブジェクトが含まれているSWFコンテンツを生成する場合、SetTabIndexタグは、tabIndexプロパティよりも有用である。
最小ファイル形式のバージョンは、SWF7です。

|フィールド|型|コメント|
| --- | --- | --- |
|Header|RECORDHEADER|タグタイプ = 66|
|Depth|UI16|キャラクターの深度|
|TabIndex|UI16|タブオーダー値|

### 移動 
* 前のページ : [ScriptLimits](制御タグ_ScriptLimits)
* 次のページ : [FileAttributes](制御タグ_FileAttributes)
